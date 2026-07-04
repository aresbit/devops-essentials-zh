# 第3章 Docker Compose 与多容器应用

## 3.1 引言：从单容器到多容器编排

在前两章中，我们学习了 Linux 网络协议栈 (TCP/IP、DNS、HTTP) 和 Docker 容器技术的基础。在 CIS-1912 的 Jarvis 项目中，我们构建了一个 monorepo，其中每个服务 (service) 都是一个独立的 `uv` 项目，并通过 `dotenv` 范式加载环境变量或 `.env` 文件进行配置。我们为每个服务编写了 Dockerfile，将其容器化。然而，运行 Jarvis 的本地开发环境很快变得痛苦起来：我们必须为每个服务打开一个终端并手动运行其容器，确保端口的正确映射；如果增加新服务（如 chat），局面只会更糟；每次修改代码后还需要重新构建镜像并启动容器。

这就引出了本章的核心主题：**Docker Compose**。Docker Compose 是一个用于定义和运行多容器应用 (multi-container application) 的工具。它允许我们通过一个 YAML 文件 (`compose.yml`) 将整个应用定义为一组容器的集合，并通过单独一条 `docker compose up` 命令启动所有服务。虽然 Docker Compose 主要用于本地开发环境（生产环境通常不推荐），但它是理解容器编排思想的入口，也是学习 Kubernetes 之前不可或缺的一步。

## 3.2 多服务系统的数学模型

### 3.2.1 服务依赖图

一个多容器应用可以形式化地表示为一个有向图 (directed graph)：

$$G = (S, D)$$

其中 $$S$$ 是服务集合 (services)，$$D$$ 是依赖关系集合 (dependencies)。有向边 $$s_i \to s_j$$ 表示服务 $$s_j$$ **依赖**于服务 $$s_i$$ — 换句话说，$$s_i$$ 必须先于 $$s_j$$ 启动。在 Jarvis 项目中，典型的依赖关系为：

$$s_{\text{database}} \to s_{\text{api}} \to s_{\text{frontend}}$$

即前端依赖 API，API 依赖数据库。

Docker Compose 通过 `depends_on` 指令声明这些依赖关系，引擎内部执行**拓扑排序** (topological sort) 来确定服务启动的顺序。拓扑排序保证：对于每一条有向边 $$s_i \to s_j$$，$$s_i$$ 在排序中出现在 $$s_j$$ 之前。如果依赖图中存在环 (cycle)，则拓扑排序失败，意味着存在循环依赖 — 这在实践中通常表示架构设计上的问题。

### 3.2.2 健康检查谓词

`depends_on` 仅保证启动顺序，不保证服务已**就绪** (ready)。例如，数据库容器可能已经启动，但数据库进程仍在初始化中，此时 API 连接数据库会失败。为了建模服务的就绪状态，我们引入健康检查谓词 (health check predicate)：

$$H(s, t) = \begin{cases} \text{true} & \text{if service } s \text{ is healthy at time } t \\ \text{false} & \text{otherwise} \end{cases}$$

一个健康的服务 $$s$$ 在时间 $$t$$ 满足 $$H(s, t) = \text{true}$$，这意味着它不仅进程在运行，而且能够正确响应请求。Docker Compose 支持 `healthcheck` 指令来定义健康检查的条件（如定期执行 `curl` 或 `pg_isready`）。配合 `depends_on` 的 `condition: service_healthy` 子句，可以实现真正的启动顺序保证。

## 3.3 YAML 语法概览

Docker Compose 文件采用 YAML (YAML Ain't Markup Language) 格式，这是一种为人类可读性而设计的序列化格式，在 DevOps 工具链中无处不在 (Docker、Kubernetes、Terraform、CI/CD)。文件扩展名可以是 `.yaml` 或 `.yml`。

YAML 的核心语法要素：

- **键值对 (scalars)**：`name: "John Doe"`, `age: 30`, `is_active: true`
- **字符串**：简单字符串可省略引号 (`simple_string: Hello World`)；包含特殊字符时需加引号；多行字符串使用 `|` 保留换行或 `>` 折叠为单行
- **列表/数组**：两种写法 —
  * 块式: `- apple` 缩进列表
  * 流式: `[red, green, blue]`
- **嵌套对象 (maps)**：通过缩进定义层级关系
- **缩进**：YAML 中缩进定义了作用域 (scope)，通常使用 2 个空格

## 3.4 Docker Compose 规范：三大核心概念

Docker Compose 规范引入了三个顶层对象 (top-level objects)：**services**、**networks** 和 **volumes**。

### 3.4.1 Services (服务)

一个 service 对应一个运行中的容器 (one service = one container)。服务定义的核心字段如下：

- `image`: 指定使用的镜像，例如 `nginx:alpine`、`postgres:15`
- `build`: 从本地 Dockerfile 构建镜像，例如 `build: ./backend`
- `ports`: 端口映射，格式为 `"host_port:container_port"`，例如 `"3000:3000"`
- `environment`: 内联环境变量
- `env_file`: 从本地文件注入环境变量，例如 `- ./api/.env`
- `depends_on`: 声明启动依赖，例如 `- database`
- `restart`: 重启策略，取值包括 `no`、`always`、`on-failure`、`unless-stopped`
- `volumes`: 挂载卷或本地目录
- `networks`: 将服务加入指定的网络

### 3.4.2 Networks (网络)

默认情况下，Compose 会为所有服务创建一个默认网络 (default network)，服务之间可以使用**服务名称作为主机名**进行通信 — 例如 `http://api` 将解析到 API 服务的容器 IP。如果需要从安全角度隔离不同服务之间的网络连接，可以显式定义多个网络并将服务加入其中。

### 3.4.3 Volumes (卷)

卷用于持久化数据，使得数据在容器重启和更新后得以保留。有两种基本形式：命名卷 (named volume) 由 Docker 管理存储位置；绑定挂载 (bind mount) 将宿主机上的某个目录映射到容器内的路径。后者对于本地开发尤其有用 — 例如将 `./api/app` 挂载到容器的 `/app`，使得代码修改能被容器内的 FastAPI 热重载 (hot reload) 检测到。

## 3.5 Docker Compose 的网络模型

Docker Compose 的网络模型基于 Docker 的嵌入式 DNS (embedded DNS) 机制。每个 Compose 项目中运行的容器都会自动配置 DNS 解析，DNS 服务器地址为 `127.0.0.11`。

其工作原理可以形式化地描述为一个名称解析函数：

$$R: \text{ServiceName} \to \text{ContainerIP}$$

给定一个服务名称 $$n$$，DNS 查询返回该服务对应容器的内部 IP 地址。这意味着在 compose.yml 中定义的服务 `api` 可以被同一网络中的其他服务通过主机名 `api` 直接访问，而无需硬编码 IP 地址。

当需要网络隔离时，Docker Compose 支持自定义网络的声明式配置。网络驱动 (network driver) 通常为 `bridge` 类型。通过设置 `internal: true` 可以阻止外部访问该网络，这在数据库与 API 之间的"后端网络" (db-tier) 场景中非常有用 — 数据库只对 API 服务可见，外部流量无法直接访问。

总结网络模型的三个关键特性：

1. **服务发现 (service discovery)**：通过嵌入式 DNS `127.0.0.11` 实现服务名到 IP 的动态解析
2. **网络隔离**：通过将不同服务分配到不同网络，实现安全分段
3. **声明式配置**：网络拓扑在 compose.yml 中静态声明，运行时自动配置

## 3.6 卷与数据持久化的形式化分析

### 3.6.1 绑定挂载与命名卷

Docker Compose 支持两种卷挂载方式：

- **绑定挂载 (bind mount)**：`./api/app:/app` — 将宿主机的相对路径 `./api/app` 映射到容器内 `/app`。容器对路径内文件的修改直接反映到宿主机文件系统。适用于开发热重载场景。
- **命名卷 (named volume)**：`db_data:/var/lib/postgresql/data` — `db_data` 是由 Docker 管理的卷，存储在 Docker 的数据目录中。适用于需要持久化但不需要直接访问文件的生产数据。

### 3.6.2 Copy-on-Write 与 Overlay Diff

Docker 镜像采用分层文件系统 (layered filesystem)。当容器启动时，Docker 在镜像层之上添加一个可写层 (writable layer)，也称为容器层 (container layer)。所有对容器文件系统的修改都写入这个可写层，而底层镜像层保持不变。这就是 **copy-on-write (CoW)** 策略的核心。

从集合论的角度，我们可以将容器的文件系统建模为：

$$V_{\text{container}} = V_{\text{image}} \cup \Delta_{\text{container}}$$

其中 $$V_{\text{image}}$$ 是镜像层的只读文件集合 (由 Dockerfile 中每一层累积而成)，$$\Delta_{\text{container}}$$ 是容器可写层中新增或修改的文件的 diff 集合。$$V_{\text{image}}$$ 在多个容器实例之间共享，而 $$\Delta_{\text{container}}$$ 是每个容器私有的 — 容器删除后，$$\Delta_{\text{container}}$$ 随之丢失。

当使用绑定挂载时，情况变为：

$$V_{\text{container}} = V_{\text{image}} \cup V_{\text{host}}^{\text{mounted}} \cup \Delta_{\text{container}}$$

其中 $$V_{\text{host}}^{\text{mounted}}$$ 是挂载的宿主机目录。挂载路径上容器层的写操作直接穿透到宿主机文件系统。使用命名卷时，$$V_{\text{host}}^{\text{volume}}$$ 代替了 $$V_{\text{host}}^{\text{mounted}}$$，数据仍由 Docker 管理但独立于容器生命周期。

## 3.7 声明式规范的形式化分析

Compose 文件是一种**声明式规范** (declarative specification)：它描述了系统的**期望状态** (desired state)，而不是到达该状态的具体步骤。这与命令式脚本形成了鲜明对比。

我们可以将 Compose 文件定义为一个映射函数：

$$f: \text{Docker Compose File} \to \text{Docker CLI Commands}$$

对于 compose.yml 中声明的每项配置，$$f$$ 将其"编译"为一组等价的原生 Docker 命令。例如，Compose 文件中的一段声明：

```yaml
services:
  api:
    build: ./backend
    ports:
      - "3000:3000"
    depends_on:
      - database
```

等价于以下命令式操作序列：

```bash
docker build -t api ./backend
docker network create app_default
docker run -d --name api --network app_default -p 3000:3000 api
```

声明式方法的优势体现在以下几个方面：

1. **简洁性**：一个 YAML 文件替代了数十条 shell 命令
2. **可复现性**：compose.yml 是自文档化的基础设施描述，任何开发者克隆后执行 `docker compose up` 即可获得一致的开发环境
3. **可版本化**：作为纯文本文件，compose.yml 可以纳入 Git 版本控制，基础设施的变更历史与代码变更历史统一管理
4. **幂等性**：多次执行 `docker compose up` 得到相同的结果 — 如果容器已经在运行且配置未变更，Compose 不会重复创建

## 3.8 资源约束的数学模型

在多容器应用中，所有容器共享宿主机的物理资源。设宿主机总 CPU 为 $$C_{\text{host}}$$，总内存为 $$M_{\text{host}}$$。对于 Compose 中声明的每个服务 $$s \in S$$，其所需 CPU 为 $$C_s$$，内存为 $$M_s$$。则可行性约束为：

$$\sum_{s \in S} C_s \leq C_{\text{host}} \quad \land \quad \sum_{s \in S} M_s \leq M_{\text{host}}$$

Docker Compose 通过 `deploy.resources` 指令（在 Swarm 模式下）或 Compose v2 的 `cpu_count`、`mem_limit` 等指令来声明资源限制。虽然 Docker Compose 本身不执行严格的准入控制 (admission control)，但理解和计算总资源需求对于避免容器因资源争抢 (resource contention) 导致的性能退化至关重要。

实际工程中，我们还需要考虑资源过剩分配 (overcommit) 的权衡。生产环境中，保守的做法是确保：

$$\sum_{s \in S} C_s^{\text{limit}} \leq 0.8 \cdot C_{\text{host}}$$

即预留 20% 的 CPU 给操作系统和 Docker 守护进程。内存的超额分配 (overcommit) 后果更严重 — 当 $$\sum M_s > M_{\text{host}}$$ 时，OOM Killer (Out-of-Memory Killer) 会随机终止容器，这在生产系统中是不可接受的。

## 3.9 重启策略与马尔可夫链模型

Docker Compose 定义了四种重启策略，这些策略刻画了容器在退出后的行为。我们用一个有限状态马尔可夫链 (finite-state Markov chain) 来建模重启策略下的容器生命周期。

### 3.9.1 状态空间

$$\mathcal{S} = \{\text{running}, \text{stopped}, \text{restarting}, \text{dead}\}$$

其中 `dead` 是吸收态 (absorbing state) — 一旦进入此状态，容器不会自动恢复。

### 3.9.2 状态转移

定义以下参数：

- $$\lambda$$：故障率 (failure rate)，即容器从 running 状态退出的概率
- $$\beta$$：重启概率 (restart probability)，取决于具体的重启策略
- $$\rho$$：恢复概率 (recovery probability)，即重启成功的概率

状态转移规则：

**running → stopped**：以概率 $$\lambda$$ 发生。容器因内部错误、OOM、信号等原因退出。等价地，容器以概率 $$1 - \lambda$$ 保持在 `running` 状态。

**stopped → restarting**：转移概率 $$\beta$$ 由重启策略决定：

- `no`: $$\beta = 0$$，容器直接进入 `dead` 状态 (从不自动重启)
- `always`: $$\beta = 1$$，无论退出原因如何，总是尝试重启
- `on-failure`: $$\beta = 1$$ 当且仅当退出码 $$\neq 0$$；退出码 $$= 0$$ 时 $$\beta = 0$$
- `unless-stopped`: $$\beta = 1$$，除非 Docker 守护进程收到显式的 `docker stop` 命令

**restarting → running**：以概率 $$\rho$$ 成功恢复。$$\rho$$ 取决于容器启动逻辑的正确性、外部依赖的可用性等因素。

**restarting → dead**：以概率 $$1 - \rho$$ 恢复失败。Docker Compose 会实施退避策略 (backoff strategy) — 每次重启尝试之间的间隔逐渐增大，直到达到最大重试次数后放弃，容器进入 `dead` 吸收态。

### 3.9.3 设计含义

重启策略的选择取决于服务的特性。无状态 Web 服务通常使用 `unless-stopped`，因为它可以在任何时间安全重启。数据库服务则需要谨慎 — 自动重启可能掩盖底层的数据损坏问题。`on-failure` 策略在开发环境中很有用：如果程序正常退出 (exit code 0)，不重启；如果因 bug 崩溃 (exit code non-zero)，则自动重启以便调试。

## 3.10 Docker Compose CLI 实战

日常开发中最常用的 Docker Compose 命令：

| 命令 | 功能 |
|------|------|
| `docker compose up` | 启动 compose.yml 中定义的所有服务 |
| `docker compose up -d` | 在后台 (detached mode) 启动服务 |
| `docker compose down` | 停止并移除所有服务、网络 (卷默认保留) |
| `docker compose down -v` | 停止并移除服务、网络、**以及卷** (销毁数据) |
| `docker compose ps` | 查看所有容器的运行状态 |
| `docker compose logs` | 查看所有容器的日志 (detached 模式下特别有用) |
| `docker compose build` | 重新构建所有服务的镜像 |
| `docker compose restart` | 重启所有服务 |

`-d` (detached) 标志将容器放到后台运行，释放终端。此时使用 `docker compose logs` 查看聚合日志；如果需要跟踪实时日志，可以追加 `-f` (follow) 标志。

## 3.11 本章小结

本章从 Jarvis 项目多容器管理的痛点出发，引入了 Docker Compose 作为本地多容器编排的解决方案。我们从数学角度形式化了服务依赖图、健康检查谓词、文件系统模型、资源约束和重启策略，建立了一个从声明式 YAML 规范到实际容器运行时的完整认知模型：

1. Docker Compose 将多容器应用定义为一个 YAML 声明式规范文件
2. 服务依赖图 $$G = (S, D)$$ 指导拓扑排序决定启动顺序
3. 嵌入式 DNS `127.0.0.11` 提供服务发现功能
4. 卷挂载通过 copy-on-write 机制实现数据持久化
5. 资源约束 $$C_s, M_s$$ 需满足总和不超过宿主机容量
6. 重启策略可以建模为马尔可夫链，帮助理解容器在故障后的行为

掌握了 Docker Compose，我们就具备了在本地运行和开发完整微服务应用的能力。在后续章节中，我们将学习数据库迁移、后台任务，并最终走向 Kubernetes — 面向生产环境的容器编排平台。

---

**[上一章：Docker 容器基础 (ch02)]** &nbsp;&nbsp;\|&nbsp;&nbsp; **[下一章：数据库迁移与后台任务 (ch04)]**
