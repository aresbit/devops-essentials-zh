# 第七章: Terraform：基础设施即代码

## 一、动机：为什么需要基础设施即代码

在前面几章中，我们已经掌握了容器编排与云服务的基本能力。但还有最后一个环节：如何可靠地管理硬件基础设施？如果像上一章那样通过 AWS 控制台手动启动实例，会产生一系列严重问题：

- **可复现性** (Reproducibility)：你能精确重建同样的环境吗？当需要开发 (dev)、预发布 (staging) 和生产 (prod) 三套环境时，手动操作几乎不可能保持一致性。
- **易出错** (Error-Prone)：忘记某个步骤、控制台或 CLI 中的一处拼写错误，就可能导致部署失败甚至生产事故。
- **无历史** (No History)：基础设施在何时被谁做了哪些变更？一个月前的基础设施长什么样？没有记录就无法审计和回滚。
- **难以协作** (Poor Collaboration)：如何对基础设施变更进行 Code Review？多人操作同一套资源时如何避免冲突？

**基础设施即代码** (Infrastructure as Code, IaC) 正是解决这些问题的方案。IaC 的核心理念是：像管理软件代码一样，用版本化的配置文件 (configuration files) 来管理基础设施。配置文件进入 Git，变更走 Pull Request 流程，环境可被精确复现，而配置本身就成为活的文档。

IaC 工具分为两大阵营：

| 类型 | 代表工具 | 特点 |
|------|----------|------|
| **云绑定** (Cloud-Specific) | AWS CloudFormation, Azure Resource Manager | 与单一云平台深度集成，功能强大 |
| **云无关** (Cloud-Agnostic) | Terraform, Pulumi, Ansible | 跨多个云提供商，灵活统一 |

本书选择 **Terraform**——HashiCorp 出品的开源 IaC 工具，因为它支持最广泛的云提供商，使用声明式配置语言 (HashiCorp Configuration Language, HCL)，并且拥有成熟的社区生态。

## 二、声明式 IaC 的数学模型

要深入理解 Terraform，必须首先理解 **声明式** (Declarative) 模型的数学本质。声明式配置与命令式 (Imperative) 脚本的根本区别在于：你描述**目标状态** (desired state)，而非执行步骤。

### 2.1 声明式程序作为不动点

定义基础设施的状态空间为所有可能的资源配置集合。一个声明式程序 $$P$$ 可以被建模为一个从当前状态到目标状态的映射：

$$\text{apply}: S_{\text{current}} \times P \to S_{\text{target}}$$

其中 $$S_{\text{target}}$$ 是资源依赖图 (resource dependency graph) 的**最小不动点** (least fixpoint)。换言之，Terraform 反复计算资源之间的依赖关系，直到整个基础设施图收敛到一个一致的状态——即 $$S_{\text{target}} = \text{apply}(S_{\text{current}}, P)$$ 满足 $$S_{\text{target}} = \text{apply}(S_{\text{target}}, P)$$（幂等性）。

这种声明式方法的优势在于：无论当前基础设施处于什么中间状态（可能是上次部署失败遗留的半成品），Terraform 总是能计算出通向目标状态的差异路径，并逐步收敛。

### 2.2 资源依赖图：DAG 拓扑排序

Terraform 配置中的资源形成了一张**有向无环图** (Directed Acyclic Graph, DAG)：

$$G = (R, E)$$

其中：
- $$R = \{r_1, r_2, \dots, r_n\}$$ 是资源集合（如 EC2 实例、S3 桶、安全组等）
- $$(r_i, r_j) \in E$$ 当且仅当资源 $$r_j$$ 引用了资源 $$r_i$$ 的某个属性（如 `aws_instance.web.subnet_id`），即 $$r_j$$ 依赖于 $$r_i$$

Terraform 通过**拓扑排序** (topological sort) 确定资源创建顺序。一个总顺序 $$\prec_{\text{provision}}$$ 必须满足：

$$r_i \prec_{\text{provision}} r_j \implies (r_i, r_j) \notin E^+$$

其中 $$E^+$$ 是依赖关系的传递闭包。这意味着如果 $$r_j$$ 间接依赖 $$r_i$$，那么 $$r_i$$ 必须在 $$r_j$$ 之前被创建。同时，Terraform 会并行创建所有入度为 0 的资源（即无依赖的资源），从而最大化并发度。

### 2.3 Provider 模型与 CRUD 操作

Terraform 的 Provider 是连接配置与云 API 的适配层。每个 Provider（如 AWS Provider、Kubernetes Provider）为每种资源类型定义了四个基本操作，构成 CRUD 模型：

$$\{\text{Create}, \text{Read}, \text{Update}, \text{Delete}\}$$

每个操作必须满足**幂等性** (idempotency) 保证：
- $$\text{Create} \circ \text{Create} = \text{Create}$$（多次 Create 只创建一个资源）
- $$\text{Read}$$ 操作返回资源的当前实际状态，不产生副作用
- $$\text{Update}$$ 将资源从当前状态过渡到目标状态
- $$\text{Delete}$$ 操作后该资源不再存在，重复 Delete 为 no-op

Provider 通过插件机制加载，在 `terraform init` 阶段下载并安装。

### 2.4 状态管理与确定性函数

Terraform 的状态 (State) 是基础设施的真实记录，存储为 JSON 格式的 `terraform.tfstate` 文件。状态本质上是一个**键值存储** (key-value store)，将配置中的资源标识符映射到实际云资源的 ID 和属性。

状态可以通过**后端** (Backend) 远程存储（如 S3、Terraform Cloud），并支持通过分布式锁 (Distributed Lock，如 DynamoDB 表或 Consul) 防止并发写冲突。

从数学上看，状态是配置和先前状态的**确定性函数**：

$$S_{t+1} = f(P, S_t)$$

这意味着给定相同的配置 $$P$$ 和相同的起始状态 $$S_t$$，Terraform 总是产生相同的目标状态 $$S_{t+1}$$。这也是 Terraform 能够实现可复现基础设施的数学基础。

## 三、核心概念：Provider、Resource 与 HCL

Terraform 有三大核心概念：

**1. Provider（提供者）**：与特定平台 API 交互的插件。例如：

```hcl
# 配置 AWS Provider
provider "aws" {
  region = "us-east-1"
}

# 配置 Kubernetes Provider
provider "kubernetes" {
  config_path = "~/.kube/config"
}
```

**2. Resource（资源）**：你要创建和管理的基础设施对象。语法为 `resource "type" "name"`：

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "MyWebServer"
  }
}
```

Terraform 还可以通过 `helm_release` 资源直接管理 Kubernetes 应用：

```hcl
resource "helm_release" "nginx" {
  name      = "nginx"
  chart     = "../k8s/charts/nginx"
  namespace = "default"

  values = [
    file("nginx-values-prod.yaml")
  ]
}
```

**3. State（状态）**：Terraform 记录已管理基础设施的清单，映射配置文件中的资源到真实的云端资源 ID，并追踪元数据和依赖关系。

**HCL 语言**支持变量和输出来增强可复用性：

```hcl
# 变量定义
variable "instance_type" {
  default = "t2.micro"
}

# 资源引用变量
resource "aws_instance" "app" {
  instance_type = var.instance_type
  ami           = "ami-12345678"
}

# 输出有用的信息
output "instance_ip" {
  value = aws_instance.app.public_ip
}
```

## 四、Terraform 工作流与 Plan 计算

Terraform 的工作流清晰且简洁：Write -> Init -> Plan -> Apply -> Destroy。

### 4.1 五步工作流

**Step 1: Write** —— 在 `.tf` 文件中定义基础设施配置：

```hcl
# main.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

**Step 2: Init** —— `terraform init` 下载所需的 Provider 插件，初始化状态存储后端，准备工作目录。首次进入 Terraform 目录、新增 Provider 或更改后端配置时需要执行。

**Step 3: Plan** —— `terraform plan` 预览将要发生的变更，不执行任何实际操作（安全可运行）。输出显示将要创建、更新或删除的资源。

**Step 4: Apply** —— `terraform apply` 再次显示计划并请求确认，然后创建或更新基础设施，同时更新状态文件。

**Step 5: Destroy** —— `terraform destroy` 移除所有被管理的资源，清理测试环境时非常有用（生产环境极少使用）。

### 4.2 Plan 的 Diff 算法

`terraform plan` 的核心是一个**三路差异算法** (three-way diff)，它比较三个输入：

- 当前实际状态 $$S_{\text{actual}}$$（通过 Provider 的 Read 操作从云端获取）
- TF 状态文件中记录的状态 $$S_{\text{state}}$$
- 配置文件声明的期望状态 $$S_{\text{desired}}$$

Plan 的计算结果为三个集合：

$$(C, D, U) = \text{diff}(S_{\text{current}}, S_{\text{desired}})$$

其中：
- $$C$$ (Create) —— 在配置中存在但状态中不存在的资源，需要新创建
- $$D$$ (Delete) —— 在状态中存在但配置中不存在的资源，需要销毁
- $$U$$ (Update) —— 配置中的属性值与状态中的不一致，需要原地修改

`terraform plan` 的输出是这三个集合的并集所对应的 API 调用序列（已按拓扑排序）。

### 4.3 状态漂移检测

**状态漂移** (State Drift) 是指实际基础设施状态与 Terraform 状态文件记录不一致的情况——通常由手动修改引发。漂移量定义为：

$$\text{drift} = S_{\text{actual}} - S_{\text{state}}$$

当 drift 不为空时，Terraform 需要在下次 `apply` 时执行**协调** (reconciliation)。协调本质上是一个**收敛问题** (convergence problem)：Terraform 通过重复执行 Read-Plan-Apply 循环，使实际状态向声明状态收敛。若漂移是由手动修改导致的（如有人在 AWS 控制台中手动变更了安全组），Terraform 会在 Plan 中检测到差异并提出修正方案，将资源恢复到配置定义的状态。

## 五、Terraform 模块系统

### 5.1 模块组合的数学描述

**模块** (Module) 是 Terraform 的可复用配置单元，类似于 Helm Chart。一个模块封装了一组相关的资源及其配置。

模块组合是**集合的并**操作（同名资源冲突时拒绝合并）：

$$M(A, B) = M_A \cup M_B$$

每个模块通过两个接口与环境交互：

**变量接口** (Variable Interface)：

$$\text{var}(M) = \{v_1 : \tau_1, v_2 : \tau_2, \dots, v_k : \tau_k\}$$

其中 $$v_i$$ 是变量名，$$\tau_i$$ 是其类型（如 `string`、`number`、`list(string)` 等）。

**输出接口** (Output Interface)：

$$\text{out}(M) = \{o_1, o_2, \dots, o_m\}$$

输出暴露了模块内部资源的关键属性，供外部引用（如 VPC 模块输出 `public_subnet_id`，EC2 实例模块引用该输出以确定部署子网）。

### 5.2 模块使用示例

```hcl
# 使用模块创建 VPC
module "vpc" {
  source      = "./modules/vpc"
  vpc_cidr    = "10.0.0.0/16"
  environment = "prod"
}

# 引用模块输出
resource "aws_instance" "web" {
  subnet_id = module.vpc.public_subnet_id
}
```

### 5.3 推荐项目结构

```
myapp/terraform/
  main.tf           # 主资源定义
  variables.tf      # 输入变量
  outputs.tf        # 输出值

  environments/
    dev.tfvars      # 开发环境变量值
    prod.tfvars     # 生产环境变量值

  modules/          # 可复用模块
    networking/
    compute/
```

## 六、团队协作与状态管理

单人使用时，本地 `terraform.tfstate` 足够。但在团队环境中，多人无法安全共享本地状态文件——这会导致竞态条件和状态覆盖。

**解决方案**：使用远程后端 (Remote Backend) 存储状态，并通过分布式锁 (Distributed Lock) 防止并发 `apply`：

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"

    # 启用 DynamoDB 锁
    dynamodb_table = "terraform-locks"
  }
}
```

DynamoDB 表提供强一致性读写的分布式锁语义：任何 `terraform apply` 操作在执行前必须获取该锁，确保同一时刻只有一个进程在修改基础设施。如果锁已被持有，后续的 `apply` 会阻塞等待或超时报错。

## 七、常见部署模式

Terraform 与 Helm/Kubernetes 的关系有两种常见模式：

| 模式 | 描述 | 适用场景 |
|------|------|----------|
| **Terraform + Helm 分离** | Terraform 管理基础设施（K8s 集群、VPC、数据库），Helm/kubectl 部署应用 | 大组织：平台团队管理 Terraform，应用团队管理 Helm |
| **Terraform 统管** | 所有资源（基础设施 + Helm Chart）都在 Terraform 中管理 | 小团队：统一工具链，`terraform apply` 一步完成 |

前者职责边界清晰，但需要维护两套工具链；后者统一管理更简单，但大规模基础设施的 Plan/Apply 可能较慢，且基础设施变更可能影响应用部署。

## 八、变量设置与输出

Terraform 支持多种变量设置方式（优先级从高到低）：

```bash
# 命令行传参（最高优先级）
terraform apply -var="environment=prod"

# 变量文件
terraform apply -var-file="prod.tfvars"

# 环境变量
export TF_VAR_secret_password=asdfasdf
terraform apply

# 交互提示（未设置时）
terraform apply
# var.environment
#   Enter a value:
```

输出使关键信息对外可见：

```hcl
# outputs.tf
output "instance_public_ip" {
  description = "Public IP of the web server"
  value       = aws_instance.web.public_ip
}
```

执行后通过 `terraform output` 即可获取这些计算值。

## 九、本章小结

本章从 IaC 的动机出发，构建了理解 Terraform 所需的核心概念体系。关键要点：

1. **声明式不动点模型**：Terraform 通过声明式配置定义目标状态，其运行引擎本质上是寻找资源依赖图的最小不动点。
2. **DAG 与拓扑排序**：资源间的依赖关系形成有向无环图，Terraform 通过拓扑排序确定创建顺序并最大化并行度。
3. **CRUD 与幂等性**：每个资源类型的 Provider 实现 Create/Read/Update/Delete 四种操作，均需满足幂等性保证，确保重复执行不产生副作用。
4. **Plan 的 Diff 算法**：通过比较当前状态与期望状态，计算出 Create/Delete/Update 三组差异，实现可预览、可审查的变更。
5. **状态漂移与收敛**：手动修改会导致状态漂移，Terraform 的协调机制是一个收敛过程，将实际状态拉回声明目标。
6. **模块化组合**：模块通过变量接口和输出接口实现可组合的 IaC 抽象，支持从简单到复杂的渐进式组织。

Terraform 是本书 IaC 工具链的核心。在下一章中，我们将进入 CI/CD 领域，学习如何通过持续集成与持续交付自动化构建、测试和部署流程。

<div style="text-align: center; margin-top: 3rem;">
<a href="ch06_云与Kubernetes.md" style="margin-right: 2rem;">← 第六章：云与Kubernetes</a>
<a href="ch08_持续集成与持续交付.md">第八章：持续集成与持续交付 →</a>
</div>
