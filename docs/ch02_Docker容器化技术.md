# 第2章 Docker 容器化技术 (Containers & Configs)

## 一、部署之痛：为什么需要容器？

考虑一个经典的软件开发场景：你的 FastAPI 服务在本地运行完美——

```
uv run fastapi dev main.py
```

现在，你要把它部署到另一台机器上。问题随之而来：Python 版本是否一致？系统依赖（如 `curl`，OpenSSL）是否已安装？环境变量是否已设置？换一台完全不同的机器（例如从 macOS 开发机到 Linux 生产服务器），这些问题成倍增加。

我们需要的核心能力是**可移植性** (portability)——代码能够在不同环境中一致地运行。包管理器 (package manager) 确保依赖版本正确，但它不能管理 Python 本身，也不能管理系统级的配置。

一个朴素的想法是：直接把整台机器镜像到生产环境。但这样做笨重、低效、难以维护——我们需要一种更精细的抽象。

## 二、容器化的直觉：应用层虚拟化

**容器化** (containerization) 的核心直觉是：能否在**应用层面**使用类似虚拟机的隔离，而不必虚拟化整个操作系统？

- 我们通过代码定义环境，产生**镜像** (image)——可以把它想象为蓝图 (blueprint)
- 任何人运行这个镜像，就会派生出一个**容器** (container)——蓝图实例化出的对象
- 容器是**自包含的** (self-contained)、**可移植的** (portable) 执行环境

### 2.1 容器 vs. 虚拟机

虚拟机 (VM) 在每个 VM 内运行完整的客户操作系统 (guest OS)，通过 hypervisor 与宿主硬件交互。这提供了强隔离，但代价高昂：每个 VM 都需要独立的 OS 内核、内存占用、启动时间。

容器则直接在**宿主操作系统内核** (host OS kernel) 之上作为软件进程运行。它们共享宿主内核，但通过内核特性（namespace, cgroups）实现隔离和资源限制。这意味着：

- 启动时间：容器秒级，VM 分钟级
- 内存开销：容器 MB 级，VM GB 级
- 镜像大小：容器可小至数 MB，VM 通常 GB 级

Docker 正是这一理念的工业级实现："Build once, run anywhere."——一次构建，随处运行。

## 三、Docker 的工作流

Docker 的工作流围绕三个核心概念展开：

**Dockerfile** — 用代码表达环境需求、配置、二进制文件的构建文件。

**镜像 (Image)** — 执行 `docker build` 从 Dockerfile 构建出的只读模板，由不可变层 (immutable layers) 堆叠而成。

**容器 (Container)** — 执行 `docker run` 从镜像派生的运行时实例，在镜像层之上添加一个可写层 (writable layer)。

三者之间的关系构成了 Docker 操作的基本循环：编写 Dockerfile $$\to$$ 构建镜像 $$\to$$ 运行容器 $$\to$$ 修改 Dockerfile $$\to$$ 重新构建。

### 3.1 Dockerfile 示例

```
# FROM 选择一个基础镜像
# Alpine 是一个极轻量的 Linux 发行版
FROM alpine:3.22

# 安装 uv —— 从另一个镜像中复制文件
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# WORKDIR 设置工作目录（后续命令的根路径）
WORKDIR /app

# COPY 从本地机器复制文件到镜像
COPY services/auth/. ./

# RUN 在镜像构建时运行命令
RUN uv sync --no-cache --link-mode=copy

# CMD 定义容器启动时的默认命令（可被运行时覆盖）
CMD ["uv", "run", "fastapi", "dev", "main.py", "-p", "8000"]
```

`CMD` 与 `RUN` 有本质区别：`RUN` 在**构建时**执行，结果固化为镜像层；`CMD` 在**运行时**执行，定义了容器的入口进程。

## 四、容器隔离模型：Linux Namespaces 的形式化

Docker 容器的隔离能力源于 Linux 内核的 **namespaces** 机制。每个 namespace 类型负责隔离系统中某一特定的全局资源。

### 4.1 Namespace 的形式化模型

将 Linux namespaces 建模为有向图 (directed graph) $$N = (V, E)$$，其中：

- 顶点集 $$V$$ 是系统中所有 namespace 实例的集合
- 边集 $$E$$ 表示父子关系：$$(u, v) \in E$$ 当且仅当 namespace $$v$$ 是从 namespace $$u$$ 中通过 clone/unshare 系统调用创建的

Docker 创建容器时，为容器分配七个独立的 namespace（Linux 5.6+），构成命名空间图中的一个新子树：

**PID namespace** — 进程 ID 隔离。容器内的进程认为自己拥有独立的 PID 空间，从 1 开始编号。容器内 PID 1 的进程在宿主中对应某个 PID $$k$$。内核维护了一个双向映射表。

**Network namespace** — 网络栈隔离。每个容器拥有独立的网络接口、IP 地址、路由表、iptables 规则。这是容器间网络隔离的基石——默认情况下，容器之间甚至不知道彼此的存在。

**Mount namespace** — 挂载点隔离。容器拥有独立的文件系统挂载视图，这允许每个容器使用不同的根文件系统——而不会影响宿主或其他容器。

**UTS namespace** — 主机名和域名隔离。容器可以拥有不同于宿主的主机名 (hostname) 和 NIS 域名。

**IPC namespace** — 进程间通信资源隔离，包括 System V IPC 对象和 POSIX 消息队列。

**User namespace** — 用户和组 ID 映射。容器内的 root 用户（UID 0）可以被映射为宿主机上的非特权用户。这是纵深防御的关键一层：即使容器内的进程"以为"自己是 root，在宿主视角下仍然权限受限。

**Cgroup namespace** — 控制组视图隔离，使得容器内进程看到的 cgroup 层级是容器私有的视图，而非宿主的全局视图。

当一个进程尝试跨 namespace 访问资源时，内核检查对应的 namespace 映射。如果目标资源不在当前进程的 namespace 实例中，访问被拒绝。形式化地，进程 $$p$$ 可以访问资源 $$r$$ 当且仅当 $$r$$ 属于 $$p$$ 所在的同一 namespace 实例（或 $$p$$ 与 $$r$$ 在同一 namespace 子树根节点的共同祖先处）。

## 五、联合文件系统：OverlayFS 的形式化模型

Docker 镜像的分层结构由**联合文件系统** (union filesystem) 实现，其中 OverlayFS 是 Linux 内核自 3.18 以来内置的默认实现。

### 5.1 分层存储的图模型

将 Docker 镜像建模为一个有向无环图 (DAG) $$G = (L_0, L_1, \ldots, L_n)$$，其中节点 $$L_i$$ 代表一个只读镜像层 (read-only layer)。$$L_0$$ 是基础层（例如 `alpine:3.22`），$$L_i$$（$$i \geq 1$$）是后续 Dockerfile 指令（如 `RUN`, `COPY`）产生的增量层。

容器启动时，OverlayFS 在只读层栈之上添加一个**可写层** (writable layer) $$L_w$$。完整的文件系统视图是所有这些层逻辑合并的结果：

$$
M(L_0, L_1, \ldots, L_n, L_w) = L_w \cup \left(\bigcup_{i=0}^n L_i\right)
$$

其中 $$\cup$$ 表示逻辑并集（logical union），遵循"上层覆盖下层" (upper-over-lower) 的合并语义。

### 5.2 合并语义 (Merge Semantics)

OverlayFS 的核心操作规则：

**读操作** — 从顶向下搜索。对于路径 $$p$$，从 $$L_w$$ 开始，依次向下查找 $$L_n, L_{n-1}, \ldots, L_0$$。返回第一个命中该路径的文件。这实现了"上层遮蔽下层"的效果——如果 $$L_w$$ 中存在文件 `/etc/config`，下层中同路径的任何版本都被"遮蔽" (whiteout)。

**写操作 (copy-on-write)** — 首次写入触发复制。容器尝试修改 $$L_i$$ ($$i < w$$) 中的文件 $$f$$ 时，OverlayFS 先将 $$f$$ 从 $$L_i$$ 复制到可写层 $$L_w$$，然后在 $$L_w$$ 的副本上进行写入。底层原有的 $$f$$ 保持不变。这确保了层共享——多个容器可以共用同一套只读层，各自的修改隔离在各自的可写层中。

**删除操作 (whiteout)** — 在 $$L_w$$ 中创建一个特殊的 whiteout 文件（字符设备，major=0, minor=0），以"覆盖"下层同名文件。在合并视图中，被 whiteout 标记的文件看起来就像不存在。

### 5.3 层的不可变性

一旦镜像层 $$L_i$$ 被构建，它就是**不可变的** (immutable)。任何修改都产生新层，而非修改旧层。这一设计原则带来了关键的工程收益：层可以被安全地共享和缓存——两个镜像如果共享相同的基础层，它们在磁盘上只存储一份，差异仅在新增的层中。

## 六、Cgroups v2：资源控制的形式模型

Linux **控制组** (control groups, cgroups) v2 提供了对容器资源使用的精细控制。Docker 通过 cgroups v2 接口来限制容器的 CPU、内存和 I/O。

### 6.1 CPU 限制

CPU 配额使用 `cpu.max` 文件中的两个参数控制：

- `$QUOTA` — 每个周期内允许使用的最大 CPU 时间（微秒）
- `$PERIOD` — 调度周期长度（微秒），默认值 $$T = 100\text{ms} = 100000\mu\text{s}$$

容器可用的 CPU 份额形式化为：

$$
C = \frac{\text{QUOTA}}{\text{PERIOD}}
$$

例如，设置 `200000 100000` 表示容器使用 2 个 CPU 核心的计算能力。当容器在一个周期内用尽其配额时，该周期剩余时间内该容器中的所有进程被**限流** (throttled)——被调度器搁置，直到下一个周期开始。

### 6.2 内存限制

内存控制是一个**硬约束** (hard constraint)：

$$
M_{\text{used}} \leq M_{\text{limit}}
$$

其中 $$M_{\text{limit}}$$ 通过 `memory.max` 文件设置。当容器的内存使用量逼近或超过限制时：

1. 内核发起内存回收 (memory reclamation)
2. 如果回收不足，触发 **OOM killer** (Out-Of-Memory killer)，按 oom_score 选择容器内进程并杀死

形式化地，令容器中所有进程的 RSS (Resident Set Size) 之和为 $$\sum_{p \in C} \text{RSS}(p)$$。当 $$\sum_{p \in C} \text{RSS}(p) > M_{\text{limit}}$$ 时，系统进入 OOM 状态。

### 6.3 统一层级 (Unified Hierarchy)

Cgroups v2 相比 v1 的关键改进是**统一层级** (unified hierarchy)：所有控制器 (CPU, memory, I/O, etc.) 统一在同一棵树上管理，消除了 v1 中不同控制器拥有独立且可能冲突的层级的问题。形式化地，v1 的模型是 $$k$$ 棵独立树（每个控制器一棵），v2 则是一棵单一树 $$T = (V, E)$$，每个节点 $$v \in V$$ 可同时激活多个控制器的控制。

## 七、Docker 镜像作为内容寻址的 Merkle DAG

Docker 镜像的内部数据结构可以建模为**内容寻址的 Merkle 有向无环图** (content-addressable Merkle DAG)。

### 7.1 层标识

每个镜像层 $$L_i$$ 由其内容的 SHA256 哈希唯一标识：

$$
\text{id}(L_i) = \text{SHA256}(\text{content}(L_i))
$$

其中 $$\text{content}(L_i)$$ 是该层中被添加、修改或删除的所有文件的 tar 归档。由于哈希的抗碰撞性 (collision resistance)，相同内容的层必然有相同的 ID——这是层共享与缓存的数学基础。

### 7.2 镜像清单 (Image Manifest)

镜像本身不是哈希堆叠而成的简单序列——镜像 ID 由**镜像清单** (manifest) 的哈希决定：

$$
\text{image\_id} = \text{SHA256}(\text{manifest})
$$

清单 $$M$$ 包含：各层 $$L_0, L_1, \ldots, L_n$$ 的 ID 列表、各层的尺寸信息、以及镜像的配置 JSON（环境变量、入口点、暴露端口等）。由于清单的哈希取决于各层 ID 的哈希，镜像 ID 构成了对全部镜像内容的 Merkle 承诺 (Merkle commitment)——任何一层被篡改，镜像 ID 将完全不匹配。

### 7.3 不可变性保障

内容寻址带来了不可变性 (immutability) 保障：一旦一个镜像在某台机器上被注册（拉取或构建），只要后续操作能够通过哈希验证，就可以确保该镜像的**全部层内容**与原始构建时完全一致。这构成了软件供应链安全 (software supply chain security) 的基础——通过校验镜像 ID，可以确保部署的代码未经篡改。

## 八、容器调度与 Bin Packing

在企业级容器编排系统（如 Kubernetes）中，调度器需将一组容器分配到一组物理节点上。此问题形式化为多维 **bin packing** 问题。

### 8.1 形式化定义

给定：
- $$n$$ 个容器 $$C = \{c_1, c_2, \ldots, c_n\}$$，每个容器 $$c_i$$ 的资源需求向量为 $$\mathbf{r}_i = (r_i^{\text{cpu}}, r_i^{\text{mem}}, r_i^{\text{disk}}, \ldots)$$
- $$m$$ 个节点 $$N = \{n_1, n_2, \ldots, n_m\}$$，每个节点 $$n_j$$ 的资源容量向量为 $$\mathbf{c}_j = (c_j^{\text{cpu}}, c_j^{\text{mem}}, c_j^{\text{disk}}, \ldots)$$

目标是找到分配函数 $$A: C \to N$$ 使得每个节点上容器资源需求之和不超过该节点的容量，且使用的节点数最小。

### 8.2 NP-Hardness 与近似算法

即使仅考虑 CPU 这一维资源，此问题等价于经典的多处理器调度问题 (multi-processor scheduling)，记为 $$P \mid \mid C_{\max}$$——使最大完成时间最小化。该问题是 **NP-hard** 的。

实践中广泛使用**首次适应递减算法** (First-Fit Decreasing, FFD)：将容器按资源需求降序排列，依次将每个容器分配给第一个有足够剩余容量的节点。FFD 提供了以下近似比保证：

$$
\text{FFD}(I) \leq \frac{11}{9} \cdot \text{OPT}(I) + 1
$$

其中 $$\text{OPT}(I)$$ 是实例 $$I$$ 的最优解，$$\frac{11}{9}$$ 是严格紧界 (tight bound)。

在实际系统中，调度器还考虑亲和性 (affinity)、反亲和性 (anti-affinity)、污点容忍 (taint toleration)、拓扑分布约束 (topology spread constraints) 等额外的维度，使得问题在实践中远比基本的 bin packing 更为复杂。

## 九、Docker 网络模型

Docker 提供多种网络驱动 (network driver)，每种驱动定义了不同的流量路径模型。

### 9.1 Bridge 网络（默认模式）

Bridge 网络使用虚拟以太网桥 (virtual Ethernet bridge `docker0`) 连接同一宿主机上的容器。数据包从容器到外部网络的完整路径：

$$
P_{\text{container}} \to \text{veth} \to \text{bridge} \ (\text{docker0}) \to \text{iptables} \ (\text{NAT}) \to \text{eth0} \to \text{network}
$$

每一步的细节：

**veth pair** — 每个容器有一对虚拟以太网设备 (virtual Ethernet pair)：一端 (`eth0`) 在容器内，另一端 (`vethXXXXX`) 在宿主机上。这对设备如同两端连接的一根网线。

**bridge** — 宿主机端的 `veth` 接口连接到 `docker0` 网桥。网桥是二层交换机 (L2 switch) 的软件实现，在同一网桥上的容器间转发以太网帧。

**iptables NAT** — 出站流量通过源地址转换 (SNAT, Source NAT)，将容器的内部 IP 替换为宿主机的 IP 地址；入站流量通过目的地址转换 (DNAT, Destination NAT)，利用端口映射规则 (`-p` 参数) 将宿主端口流量转发到对应容器的端口。

**Host binding** — 容器内应用必须绑定到 `0.0.0.0` 才能接收外部请求。绑定到 `127.0.0.1` 将仅监听容器自身的 loopback 接口，外部流量通过端口映射进入后无法被进程接收。

### 9.2 Host 网络

容器直接使用宿主机的网络栈——无 namespace 隔离。容器中的 `localhost` 就是宿主机的 `localhost`。性能最高（无 NAT 开销），但端口冲突风险大，且容器间无网络隔离。

### 9.3 Overlay 网络（跨主机通信）

Overlay 网络用于跨多台宿主机的容器间通信。通过 VXLAN 隧道，overlay 网络在物理 underlay 网络之上建立虚拟的二层网络。形式化地，两个分布在节点 $$A$$ 和 $$B$$ 上的容器通信时：

$$
P_{\text{cont}_A} \to \text{VXLAN} \ (\text{encap. UDP}) \to \text{underlay} \to \text{VXLAN} \ (\text{decap.}) \to P_{\text{cont}_B}
$$

每个原始以太网帧被封装在 UDP 数据包中传输——容器感知不到物理拓扑的存在。

## 十、Dockerfile 作为构建 DAG 与层缓存

### 10.1 构建 DAG

Dockerfile 的每条指令在构建过程中产生一个对应层。指令之间的依赖关系构成有向无环图 (build DAG)：

- `FROM` 产生根节点（基础镜像的各层）
- `COPY`, `ADD` 引入宿主机文件作为依赖
- `RUN` 的执行结果依赖于前序层的内容
- 最终 `CMD`/`ENTRYPOINT` 定义运行时的入口

形式化地，对于指令序列 $$I_1, I_2, \ldots, I_k$$，层 $$L_i$$ 由指令 $$I_i$$ /**之前所有层的累积状态** $$\bigcup_{j=1}^{i-1} L_j$$ 共同决定。

### 10.2 层缓存的形式化

Docker 构建过程中的缓存机制是提升构建效率的核心。令 $$D_i$$ 为第 $$i$$ 条指令的构建上下文 (build context)——包括该指令涉及的所有输入（COPY 的文件参数、RUN 的命令字符串等）。令 $$\text{cache}(L_i)$$ 表示此前某次构建中产生的第 $$i$$ 个缓存层。

**缓存命中条件**：层 $$L_i$$ 的缓存有效，当且仅当：

$$
\text{hash}(D_i \cup L_{i-1}) = \text{hash}(\text{cache}(L_i))
$$

即：指令的构建上下文 $$D_i$$ 与前一层的实际内容 $$L_{i-1}$$ 的联合哈希，必须与缓存中该层所记录的前序状态哈希匹配。

**缓存失效的级联效应**：一旦某条指令 $$I_k$$ 的缓存未命中（例如 COPY 的文件发生了变化），该层及其所有后续层 $$L_k, L_{k+1}, \ldots, L_n$$ 的缓存全部失效——必须重新构建。这是因为 $$L_{k+1}$$ 的缓存条件依赖 $$L_k$$ 的内容，而 $$L_k$$ 已经改变。

这一性质引出了 Dockerfile 编写的一条重要优化原则：将**最不常变化的指令放在前面**（例如先安装依赖，后复制源代码）。这样，当源代码变化时，依赖安装层仍可以命中缓存，大幅缩短构建时间。

## 十一、配置与密钥管理

### 11.1 配置问题

同一个应用在不同环境中需要不同的配置参数：

- **本地开发** (local) — 使用本地 SQLite 数据库，宽松的安全设置
- **测试环境** (dev) — 使用共享的测试数据库，模拟服务端点
- **生产环境** (production) — 加密的数据库连接串、严格的 JWT 密钥、安全的 Cookie 设置

直接将配置硬编码在代码中（如 `database_url = "sqlite:///../../jarvis.db"`）意味着部署到不同环境时需要修改源代码——这是极其危险的实践。

### 11.2 从环境变量读取

核心原则：**从运行时环境中读取配置值**。操作系统环境变量 (environment variables) 是容器间传递配置的天然通道：

- 在 Dockerfile 中使用 `ENV` 设置默认值
- 在 `docker run` 中使用 `-e` 标志覆盖：`docker run -e DATABASE_URL=... my-image`
- 在 Docker Compose 中通过 `environment` 或 `env_file` 字段管理

### 11.3 密钥与加密

配置中的密钥（如 `jwt_secret_key`）需要特别处理——绝不应以明文形式提交到版本控制系统。核心策略分层推进：

- 本地和开发环境：使用 `.env` 文件（务必在 `.gitignore` 中排除）
- 生产环境：需要加密存储与密钥管理 (key management) 基础设施，例如 Docker secrets（Swarm 模式下）、HashiCorp Vault、或云厂商的密钥管理服务 (KMS)

---

<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="ch01_网络基础与前后端范式.md">← 第1章 网络基础与前后端范式</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div><a href="ch03_Docker_Compose多服务编排.md">→ 第3章 Docker Compose 多服务编排</a></div>
</div>
