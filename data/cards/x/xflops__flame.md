# xflops/flame

⭐ 59 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/xflops/flame) · [官网](https://xflops.io) · 组织维护

**面向 AI Agent、强化学习与推理负载的分布式弹性引擎**

以 Rust 实现的分布式工作负载引擎，为核心机制提供会话级调度、高吞吐任务执行、对象缓存、应用卷与隔离运行时（gVisor 沙箱 flmbox）。提供统一 gRPC API 与 Rust/Python SDK，组件间可用 mTLS 通信，资源管理可对接 Kubernetes 或本地执行器。安装提供 Docker Compose 开发模式与裸机/VM 集群的安装脚本，附 flmctl/flmping/flmbench 等 CLI 工具与覆盖 Agent、RL、LLM serving、计算的示例集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话作用域调度：客户端持续提交任务，无需预声明副本数
- 对象缓存共享大 payload，执行器实例可在兼容会话间复用
- flmbox 通过 gVisor 沙箱运行不受信代码，支持 mTLS
- gRPC API 与 Rust/Python SDK，支持 Host/CRI shim

## 适用场景

- 跨节点弹性运行 AI Agent 工作负载
- 执行强化学习训练任务（含 TorchRL DQN 等示例）
- 部署 vLLM 离线与在线模型服务
- 运行虚拟筛选等科学计算任务

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: Flame is a distributed engine for elastic workloads — AI agents, reinforcement learning, model serving, and quantit
> L19: * **Flexibility**: A common gRPC API and first-class Rust and Python SDKs cover clients, services, agents, serving 

## 星数曲线

```mermaid
xychart-beta
    title "xflops/flame 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-16", "2026-12-19"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 59]
```

2026-11-20 57 → 2026-12-19 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `80522f9a5f21` · [字段定义](../../DATASET.md)*
