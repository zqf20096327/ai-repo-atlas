# xflops/flame

⭐ 58 · Rust · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/xflops/flame) · [官网](https://xflops.io) · 组织维护

**面向 AI Agent、强化学习等弹性工作负载的分布式运行引擎**

Flame 是一个分布式引擎，为 AI Agent、强化学习和量化计算等弹性工作负载提供大规模运行的核心机制：以 Session 组织任务组、由 Session Scheduler 通过资源管理器（如 Kubernetes）拉起 executor，executor 通过 gRPC 回连拉取任务并可在会话间复用。安全上采用 microVM 运行时与 mTLS 组件间通信，通过 gRPC 支持 Rust、Go、Python 多语言应用。提供 Docker Compose 单机启动、安装脚本部署（构建需 Rust 与 uv）、flmctl/flmping CLI 工具及 Python/Rust SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Session/Task/Executor 模型：任务组调度、executor 复用与空闲释放
- microVM 运行时隔离会话，组件间 mTLS 通信
- gRPC shim 支持多协议（gRPC/RESTful/stdio），提供 Rust 与 Python SDK
- 提供 flmctl/flmping CLI 与单节点 3 万任务基准示例

## 适用场景

- 在多节点集群上大规模运行 AI Agent 工作负载
- 运行含大量短任务的强化学习作业并公平共享资源
- 多租户环境下隔离执行量化计算任务

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: Flame is a distributed engine for elastic workloads, including AI agents, reinforcement learning, and quantitative 
> L38: **Session:** A `Session` represents a group of related tasks. The `Session Scheduler` allocates resources to each s

## 星数曲线

```mermaid
xychart-beta
    title "xflops/flame 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-30"]
    y-axis "stars" 53 --> 59
    line [54, 56, 55, 54, 57, 58, 58]
```

2026-10-28 54 → 2026-11-30 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `54e8e73f4592` · [字段定义](../../DATASET.md)*
