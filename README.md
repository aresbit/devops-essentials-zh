# DevOps 工程精要 — 从网络协议到大规模集群管理 (中文扩写版)

基于 UPenn CIS-1912 (2025 Spring) 课程的中文翻译与数学扩写版。

## 原课程

- 课程：CIS-1912 — DevOps: Deploying, Managing, and Maintaining Modern Software Systems
- 学校：University of Pennsylvania
- 原课程链接：https://www.cis1912.org/

## 内容

13 章 (导言 + 12 讲)，覆盖 DevOps 全栈知识体系:

1. **导言与课程概述** — DevOps 作为反馈控制系统的数学模型
2. **网络协议基础** — TCP/IP、排队论、拥塞控制、TLS 1.3
3. **Docker 容器化** — Namespace/Cgroups 隔离模型、Merkle DAG 镜像
4. **Docker Compose** — 多容器编排、依赖图、健康检查
5. **数据库迁移与后台任务** — Schema 迁移偏序、M/M/c 排队、Saga 模式
6. **Kubernetes 与容器编排** — 调度理论、Raft 共识、HPA 控制
7. **云计算与基础设施** — CAP 定理、Reed-Solomon 纠删码、无服务器冷启动
8. **Terraform: 基础设施即代码** — DAG 依赖解析、状态管理与漂移检测
9. **CI/CD** — 部署策略 Markov 模型、Canary 假设检验
10. **监控与可观测性** — SLO/Error Budget、时间序列分析、异常检测
11. **路由与负载均衡** — 一致性哈希、令牌桶限流、断路器模型
12. **密钥管理与安全** — Shamir 秘密分享、零信任模型、最小权限原则
13. **大规模系统的挑战** — Amdahl/Gustafson 定律、级联故障、退避策略

## 特色

- 每条 DevOps 概念都有对应的数学建模与推导
- 所有数学公式使用 LaTeX ($$...$$)，GitHub Pages 通过 MathJax 3 渲染
- 中英术语对照表
- 每章附前后导航

## 许可证

原课程内容版权归 University of Pennsylvania 所有。中文翻译与数学扩展以 CC BY-NC-SA 4.0 许可发布。
