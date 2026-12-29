# synapticore-io/marimo-flow

⭐ 17 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/synapticore-io/marimo-flow) · 组织维护

**面向科研/开发者的 PDE 物理信息神经网络多智能体编排平台**

marimo-flow 以 pydantic-ai/pydantic-graph 构建的 9 节点多智能体团队为核心，将自然语言描述的 PDE 端到端转换为 PINA 物理信息神经网络工作流：组合 Problem、设计网络、求解、训练并验证，全程经 MLflow 追踪、DuckDB 血缘存储记录。同时保留经典 core API 手动驱动 PINA。提供三种交互入口（marimo 笔记本聊天、A2A/AG-UI ASGI 服务器）与 CLI，模型配置经 config.yaml 按角色解析，支持 CPU/CUDA/Intel XPU 三种 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 节点 pydantic-graph 多智能体团队驱动 PINA 端到端工作流
- 组合优先的 PDE 编译：运行时从 EquationSpec/SubdomainSpec/ConditionSpec 生成 pina.Problem
- MLflow 追踪 + DuckDB 16 表血缘存储，支持 A2A 与 AG-UI 协议服务器
- CPU/CUDA/Intel XPU 三种 GHCR Docker 镜像与对应 compose 文件

## 适用场景

- 用自然语言求解 Poisson/Burgers/Navier-Stokes 等 PDE 并训练 PINN 代理模型
- 对已训练的 PINN 代理模型运行滚动时域 MPC 控制
- 在 marimo 反应式笔记本中做 PDE 实验并追踪实验血缘

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L20: A reactive multi-agent team orchestrates PINA / PINN workflows
> L53: |**Agent runtime**|`pydantic-ai` + `pydantic-graph`|multi-agent orchestration, typed handoffs, 9-node state machine
> L35: Natural language goes in; a `pydantic-ai` multi-agent team turns it into

## 星数曲线

```mermaid
xychart-beta
    title "synapticore-io/marimo-flow 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-29"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-30 16 → 2026-12-29 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `af8889dd2234` · [字段定义](../../DATASET.md)*
