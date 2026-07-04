[prev](ch04_容器化与Docker.md) — [next](ch06_基础设施即代码.md) — [home](./)

# 第5章 Kubernetes 与容器编排 (Kubernetes and Container Orchestration)

## 5.1 从 Docker Compose 到容器编排

### 5.1.1 Docker Compose 回顾

Docker Compose 让我们可以在单机上同时运行多个容器。通过一个 `compose.yaml` 文件声明服务，然后 `docker compose up` 一键启动，对于本地开发而言极其便利。

然而，当我们将目光投向生产环境时，Docker Compose 暴露出根本性的局限：

- **单机局限 (Single Machine)**：所有容器运行在同一台宿主机上，无法横向扩展；
- **无自愈能力 (No Auto-Recovery)**：容器崩溃后不会自动重启 (除非额外配置 restart policy)；
- **无负载均衡 (No Load Balancing)**：流量无法分发到多个实例；
- **无自动扩缩容 (No Auto-Scaling)**：不能根据负载自动增减容器数量；
- **网络能力有限 (Limited Networking)**：仅支持简单的 bridge 网络，缺乏高级路由能力。

当我们想要跨多台机器运行容器、自动重启故障容器、根据流量弹性伸缩、实现零停机滚动更新、管理服务间复杂网络以及解耦密钥与配置时，就需要一个**容器编排平台 (Container Orchestration Platform)**。

### 5.1.2 Kubernetes 的诞生

Kubernetes（简称 K8s，即 K-8 个字母-s）由 Google 基于其内部 Borg 系统的十多年运维经验开发而成，现已成为云原生计算基金会 (CNCF) 的毕业项目，是事实上的容器编排标准。

Kubernetes 提供的核心能力包括：

- 自动扩缩容与负载均衡 (Automatic Scaling and Load Balancing)
- 自愈 (Self-Healing)：自动重启失败容器、替换并重新调度
- 滚动更新与回滚 (Rolling Updates and Rollbacks)
- 服务发现与网络 (Service Discovery and Networking)

## 5.2 Kubernetes 体系结构

### 5.2.1 集群架构

Kubernetes 集群由两类节点组成：

- **控制平面 (Control Plane)**：管理整个集群——包括调度、状态监控、API 暴露等；
- **工作节点 (Worker Nodes)**：实际运行容器负载的机器。

控制平面组件包括：

- **API Server** (`kube-apiserver`)：集群的统一入口，所有操作都通过 REST API 进行，是集群的 "前门"；
- **etcd**：一致性键值存储，保存集群的所有状态数据；
- **Scheduler** (`kube-scheduler`)：负责将 Pod 调度到合适的工作节点上；
- **Controller Manager** (`kube-controller-manager`)：运行各种控制器 (Controller)，持续将集群当前状态向期望状态推进；
- **Cloud Controller Manager** (可选)：与云服务商 API 交互。

每个工作节点上运行：

- **kubelet**：每个节点上的代理，负责管理该节点上的 Pod 生命周期；
- **Container Runtime**：容器运行时 (Docker、containerd 等)；
- **kube-proxy**：处理节点上的网络规则，实现 Service 的负载均衡。

### 5.2.2 控制循环：Kubernetes 的核心数学逻辑

Kubernetes 本质上是一个**声明式控制循环 (Declarative Control Loop)**。其工作原理可以形式化地描述如下：

设用户通过清单文件或 API 声明的**期望状态**为 $$S_{\text{des}}$$ (desired state)，集群当前的**观测状态**为 $$S_{\text{obs}}$$ (observed state)。控制器持续计算二者的**差值 (Delta)**：

$$\Delta = S_{\text{des}} - S_{\text{obs}}$$

当 $$\Delta \neq 0$$ 时，控制器采取行动 $$a$$，该行动是一个以差值为自变量的函数：

$$a = f(\Delta)$$

行动的语义是"纠正"——如果 $$\Delta$$ 表明预期副本数为 3 而实际只有 2 个在运行，控制器就会创建一个新 Pod；如果超过了 3 个，则会终止多余的 Pod。这一循环可以用以下伪代码描述：

```
loop forever:
    S_obs = observe_current_state()
    Delta = S_des - S_obs
    if Delta != 0:
        act(Delta)
```

控制循环的频率、步长与阻尼是控制器设计的核心参数——过快可能导致振荡 (oscillation)，过慢则延长恢复时间 (MTTR)。这正是控制理论 (Control Theory) 在分布式系统中的经典应用。

## 5.3 Kubernetes 核心抽象

Kubernetes 引入了从微观到宏观的多层抽象：

1. **Container**：Docker 容器，我们已经熟悉；
2. **Pod**：一个或多个共享资源的容器的集合，是 Kubernetes 的最小调度单元；
3. **Node**：物理或虚拟工作机；
4. **Cluster**：由多个 Node 组成的托管集合。

### 5.3.1 Pod

**Pod** 是 Kubernetes 中最小的可部署单元。一个 Pod 包含一个或多个需要紧密耦合运行的容器，这些容器：

- 共享相同的网络命名空间 (Network Namespace)——可以通过 `localhost` 通信；
- 共享存储卷 (Volume)；
- 始终被调度到同一节点上。

大多数 Pod 只包含一个主容器。多容器 Pod 通常采用 **Sidecar 模式**——主应用容器旁搭配辅助容器，例如日志收集器 (log collector)、代理 (proxy) 或监控探针 (monitoring agent)。

### 5.3.2 Node

**Node** 是集群中的工作机，可以是物理机也可以是虚拟机。每个 Node 上都运行着 kubelet、容器运行时和 kube-proxy。一个 Node 可以承载多个 Pod。

### 5.3.3 Deployment

**Deployment** 管理一组完全相同的 Pod，是生产环境中最常用的工作负载抽象。用户只需声明：

- 使用哪个容器镜像；
- 需要多少个副本 (replicas)；
- 资源限制 (CPU、内存)。

Deployment 控制器持续确保期望的副本数得以维持——如果某个 Pod 因故障终止，Deployment 自动创建新的 Pod 来顶替。

**Deployment 的滚动更新 (Rolling Update)** 是零停机部署的核心机制。给定参数：

- `replicas`：期望副本数，记为 $$N_{\text{desired}}$$
- `maxSurge`：更新期间允许超出期望副本数的最大 Pod 数量
- `maxUnavailable`：更新期间允许不可用的最大 Pod 数量

在滚动更新过程中，新版本 Pod 逐步替换旧版本 Pod：

$$N_{\text{new}} = \min(\text{maxSurge}, \text{maxUnavailable})$$

每一步创建的新 Pod 数量需满足可用性约束：

$$\text{available} \geq N_{\text{desired}} - \text{maxUnavailable}$$

更新过程可视为一个分段函数——在每个时间步，控制器判定是否满足上述约束，若满足则推进至下一批 Pod 的替换；若不满足则等待，直至系统稳定。

### 5.3.4 Service：服务发现与负载均衡

Pod 的本质是短暂的 (ephemeral)——Pod 可能随时被替换，IP 地址也会随之改变。**Service** 为一组 Pod 提供稳定的访问端点。

Service 通过**标签选择器 (Label Selector)** 确定后端 Pod 集合，并由 **kube-proxy** 在每个节点上维护 iptables 规则以将流量转发到后端 Pod。

#### iptables 模式下的负载均衡

在 iptables 模式下，kube-proxy 为每个 Service 创建 iptables 规则链。对每个后端 Pod，在规则链中插入一条 `statistic` 匹配规则。

对于有 $$N$$ 个健康后端 Pod 的 Service：

- 随机模式下的概率分布为均等分布：

$$P(\text{pod}_i) = \frac{1}{N}, \quad i = 1, 2, \ldots, N$$

- **会话亲和性 (Session Affinity)** 通过 `recent` 模块实现：来自同一客户端 IP 的连接被映射到同一个后端 Pod，本质上是一种**一致性哈希 (Consistent Hashing)** 的近似：

$$\text{pod\_index} = H(\text{client\_ip}) \bmod N$$

其中 $$H$$ 为哈希函数。当 $$N$$ 发生变化时（Pod 增加或移除），仅需重新映射 $$O(1/N)$$ 的连接，而非全部。

### 5.3.5 etcd 与 Raft 共识算法

**etcd** 是 Kubernetes 的 "源数据库"——所有集群状态（Pod、Service、ConfigMap 等）都持久化在 etcd 中。etcd 使用 **Raft 共识算法**来保证分布式一致性。

#### Raft 核心机制

Raft 集群由 $$N$$ 个节点组成（通常 $$N = 3$$ 或 $$N = 5$$，保证能容忍少数节点故障）。

**领导者选举 (Leader Election)**：

每个节点维护一个随机的选举超时计时器，超时值从均匀分布中采样：

$$T \sim U([T_{\min}, T_{\max}])$$

典型取值为 $$T_{\min} = 150\text{ ms}, \ T_{\max} = 300\text{ ms}$$。在一个心跳周期内未收到 Leader 消息的节点，将自增任期号并转变为 Candidate，向其他节点征集选票。获得多数票的 Candidate 成为新 Leader。

**日志复制 (Log Replication)**：

Leader 将客户端请求追加到其日志中，并并行地向所有 Follower 发送 `AppendEntries` RPC。一次写入被确认为已提交 (committed) 的条件是：该日志条目已被集群中**多数节点 (Quorum)** 复制：

$$Q = \lfloor N / 2 \rfloor + 1$$

对于 3 节点集群，$$Q = 2$$；对于 5 节点集群，$$Q = 3$$。这意味着 3 节点集群可容忍 1 个节点故障，5 节点集群可容忍 2 个节点故障。

**提交索引 (Commit Index)** 的推进：Leader 追踪每个 Follower 的复制进度 (`matchIndex[i]`)。当某条日志条目的索引 $$\text{idx}$$ 满足

$$\vert \{ i \mid \text{matchIndex}[i] \geq \text{idx} \} \vert \geq Q$$

时，该条目可被安全地应用到状态机。

### 5.3.6 调度器与多维装箱问题

**Scheduler** 是 Kubernetes 的大脑——它决定每个 Pod 应该在哪个 Node 上运行。Pod 调度可以建模为经典的**多维装箱问题 (Multi-dimensional Bin Packing)**。

设 $$P$$ 为候选节点集合，$$R$$ 为资源维度集合（CPU、内存、GPU、磁盘等）。对每个节点 $$p \in P$$ 和每个资源维度 $$r \in R$$：

- `capacity(p, r)`：节点 $$p$$ 在资源维度 $$r$$ 上的总容量；
- `used(p, r)`：已使用的量；
- `req(r)`：待调度 Pod 对资源 $$r$$ 的需求量。

调度的目标是找到一个节点 $$p$$，使得放置 Pod 后集群的整体资源利用率最优。形式上：

$$\min_{p \in P} \sum_{r \in R} w_r \cdot \frac{\text{used}(p, r) + \text{req}(r)}{\text{capacity}(p, r)}$$

其中 $$w_r$$ 是资源维度 $$r$$ 的权重系数。约束条件为：对所有 $$r$$，必须满足

$$\text{used}(p, r) + \text{req}(r) \leq \text{capacity}(p, r)$$

不满足资源约束的节点将被过滤 (Filtering)。

Kubernetes 调度器使用**两阶段策略**：

1. **过滤 (Filtering/Pre-selection)**：排除不满足硬约束的节点（资源不足、污点/容忍不匹配、节点选择器不匹配等）；
2. **打分 (Scoring)**：对剩余节点进行多维度综合评分：

$$\text{score}(p) = \sum_{i} w_i \cdot f_i(p)$$

其中 $$f_i(p)$$ 是第 $$i$$ 个评分函数（如 `LeastRequestedPriority`、`BalancedResourceAllocation`、`NodeAffinityPriority` 等），$$w_i$$ 为其权重。调度器选择得分最高的节点。

### 5.3.7 Horizontal Pod Autoscaler (HPA)

**水平 Pod 自动扩缩器 (HPA)** 根据观测到的指标（如 CPU 利用率、内存使用量或自定义指标）自动调整 Deployment 的副本数。

给定当前副本数 $$N_{\text{current}}$$、当前指标值 $$\text{metric}_{\text{current}}$$ 和目标指标值 $$\text{metric}_{\text{target}}$$，期望副本数的计算公式为：

$$N_{\text{desired}} = \left\lceil N_{\text{current}} \cdot \frac{\text{metric}_{\text{current}}}{\text{metric}_{\text{target}}} \right\rceil$$

例如，若有 2 个 Pod，当前 CPU 使用率为 80%，目标为 50%：

$$N_{\text{desired}} = \lceil 2 \cdot 80 / 50 \rceil = \lceil 3.2 \rceil = 4$$

为**防止抖动 (Thrashing)**，HPA 引入两个关键的控制参数：

- **稳定窗口 (Stabilization Window)**：在缩容前，使用过去时间窗口内的最大推荐值，防止指标快速波动导致不必要的缩容。缩容决策基于：

$$\text{recommendation} = \max_{\tau \in [t-W, t]} N_{\text{desired}}(\tau)$$

其中 $$W$$ 为稳定窗口宽度（默认为 5 分钟）。

- **冷却期 (Cool-down Period)**：扩容后至少等待 $$\Delta t_{\text{cool}}$$ 才允许再次缩容；缩容后同理。这使系统在两次调整之间有足够的时间让指标稳定。

HPA 的行为本质上是一个带死区 (dead zone) 的非线性反馈控制器，其设计灵感直接来自于控制工程中的 **PID 控制器**。

## 5.4 声明式清单管理

### 5.4.1 清单文件的结构

Kubernetes 使用 YAML 格式的**清单文件 (Manifests)** 来描述资源的期望状态。每个清单文件必须包含四个核心字段：

- `apiVersion`：使用的 Kubernetes API 版本；
- `kind`：资源类型 (Pod、Deployment、Service 等)；
- `metadata`：元数据（名称、标签等）；
- `spec`：期望状态的具体规格。

这种声明式的管理方式与 Docker Compose 的 `compose.yaml` 风格一致——我们只需声明 "想要什么"，而不需要指定 "怎么做"。

### 5.4.2 使用 kubectl 操作集群

`kubectl` 是 Kubernetes 的命令行管理工具。核心命令：

```
# 应用单个清单文件
kubectl apply -f deployment.yaml

# 应用整个目录的所有清单
kubectl apply -f ./manifests/

# 查看资源状态
kubectl get pods
kubectl get deployments
kubectl get services
```

### 5.4.3 清单管理的痛点

对于一个真实的微服务应用，你可能需要管理：

- 数十个 Deployment；
- 数十个 Service；
- 多个 ConfigMap 和 Secret；
- 针对 dev / staging / prod 不同环境的差异化配置。

管理数百个 YAML 文件极易出错且难以维护。如何保持 DRY (Don't Repeat Yourself) 原则，同时处理环境特定的配置值？这就是 **Helm** 解决的问题。

## 5.5 Helm：Kubernetes 的包管理器

### 5.5.1 Helm 的设计理念

**Helm** 之于 Kubernetes，正如 `npm` 之于 Node.js，`apt` 之于 Debian。它将一组相关的 Kubernetes 清单文件打包为一个 **Chart (图表)**，通过**模板化 (Templating)** 机制实现环境差异化配置。

### 5.5.2 Chart 的目录结构

一个标准的 Helm Chart 具有以下目录结构：

```
mychart/
  Chart.yaml        # Chart 元数据（名称、版本、描述）
  values.yaml       # 默认配置值
  templates/        # Kubernetes 清单模板文件
    deployment.yaml
    service.yaml
    configmap.yaml
```

### 5.5.3 模板化机制的形式化描述

Helm 的核心是**模板渲染引擎**：将用户提供的 `values` (配置值) 与 `templates` (Go 模板) 结合，生成最终的 Kubernetes 清单文件。这一过程可以形式化地描述为一个映射函数：

$$t : \text{values} \times \text{templates} \to \text{manifests}$$

其中：

- $$\text{values}$$ 是 `values.yaml` 中定义的配置集（包括默认值与用户覆盖值）；
- $$\text{templates}$$ 是 `templates/` 目录下使用 Go 模板语法 (以 `include`、`define`、`range`、`if` 等指令编写) 的文件集合；
- $$\text{manifests}$$ 是渲染后的纯 YAML 清单文件，可以直接被 `kubectl apply` 使用。

模板中通过两对花括号引用值，例如 {% raw %}`{{ .Values.replicaCount }}`{% endraw %} 在渲染时被替换为实际数字。

### 5.5.4 环境特定配置

通过不同的 values 文件，同一 Chart 可以为不同环境生成不同的部署参数：

```
# 开发环境
helm install myapp ./mychart -f values-dev.yaml

# 生产环境
helm install myapp ./mychart -f values-prod.yaml
```

`values-dev.yaml` 可以指定 1 个副本和较低的 CPU/内存限制，而 `values-prod.yaml` 可以指定 5 个副本和更高的资源配额——Chart 模板本身完全不变。

### 5.5.5 Chart 依赖解析：拓扑排序

一个复杂的应用 Chart 可能依赖其他 Chart（例如 Web 应用依赖 PostgreSQL Chart、Redis Chart）。Helm 的依赖关系构成一个**有向无环图 (DAG)**：

- 节点：Chart；
- 边：依赖关系（从依赖方指向被依赖方）。

依赖解析过程等价于对 DAG 进行**拓扑排序 (Topological Sort)**：确保每个 Chart 在其所有依赖都安装完毕后才能安装。形式化地，对一个有 $$n$$ 个节点的依赖图，Helm 寻找一个线性顺序 $$[c_1, c_2, \ldots, c_n]$$，使得对于任意依赖边 $$c_i \to c_j$$，都有 $$j < i$$（被依赖方排在前面）。

### 5.5.6 Helm 操作的完整生命周期

```
# 安装 Chart
helm install myapp ./mychart

# 升级已安装的 Chart
helm upgrade myapp ./mychart

# 查看已安装的 Release
helm list

# 回滚到上一版本
helm rollback myapp

# 卸载
helm uninstall myapp
```

每一次 `install` 和 `upgrade` 都会产生一个新的 **Release**——Helm 将 Chart 的特定配置实例化后的版本化对象。Helm 将 Release 历史存储在集群内部（存储于 ConfigMap 或 Secret 中），这使得回滚操作可以轻松回到任意历史版本：

$$R_t \xrightarrow{\text{rollback}} R_{t-k}$$

其中 $$R_t$$ 为当前 Release 版本，$$R_{t-k}$$ 为目标历史版本。

## 5.6 Minikube：本地开发环境

在学习 Kubernetes 的过程中，我们使用 **Minikube** 在本地运行一个单节点集群。它虽然简化了集群拓扑，但其 API 和核心组件与生产集群完全一致，是学习和开发的理想平台。

核心命令：

```
minikube start     # 启动本地集群
minikube stop      # 停止集群
minikube delete    # 删除集群
```

## 5.7 总结

Kubernetes 为容器编排提供了强大的抽象层：

- **声明式控制循环**将集群运维从"执行步骤"转变为"声明目标"，控制器自主弥合期望状态与观测状态之间的差距；
- **Pod、Deployment、Service** 分别抽象了调度单元、副本管理和网络暴露，让开发者无需关心底层基础设施；
- **调度器**通过多维装箱优化在集群中高效分配资源；
- **HPA** 以反馈控制的方式实现弹性伸缩；
- **etcd 的 Raft 共识**为集群状态提供了分布式一致性保证；

而 **Helm** 通过模板化与依赖管理，解决了大规模清单文件的环境差异化与复用问题——它将渲染函数 $$t: \text{values} \times \text{templates} \to \text{manifests}$$ 和图论中的拓扑排序带入了 Kubernetes 运维的日常实践中。

在后续章节中，我们将探讨如何将 Kubernetes 与云服务商集成，以及如何通过 **基础设施即代码 (Infrastructure as Code)** 的工具链实现完整的声明式基础设施管理。

---

[prev](ch04_容器化与Docker.md) — [next](ch06_基础设施即代码.md) — [home](./)
