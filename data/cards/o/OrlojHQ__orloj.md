# OrlojHQ/orloj

⭐ 127 · Go · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/OrlojHQ/orloj) · [官网](https://orloj.dev) · 组织维护

**面向工程团队的声明式多 Agent 编排运行时**

Orloj 将多 Agent 系统的各要素（Agent、AgentSystem、ModelEndpoint、Tool、Memory、Secret、TaskSchedule/TaskWebhook、治理策略、EvalDataset 等）声明为 YAML 资源，由控制器、调度器与 worker 完成任务认领（lease/heartbeat）、模型路由、工具调用、人工审批与可观测性（trace、Prometheus、OpenTelemetry）。状态支持内存与 Postgres，消息支持顺序与 NATS JetStream。README 标明项目处于活跃开发期，1.0 前 API 与资源 schema 可能变更；快速开始通过 brew 或安装脚本获取 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 YAML 声明 agents、tools、models、policies 等资源并经控制器 reconcile
- 运行时治理：AgentPolicy、ToolPermission、ToolApproval、TaskApproval 在执行中强制生效
- 任务执行具备 lease、heartbeat、重试、幂等键与 dead-letter 状态
- 提供 CLI（orlojctl）、REST API、web console、Kubernetes CRD 等接口

## 适用场景

- 把分散的 agent 脚本迁移到版本化 manifest 统一管理
- 需要多 agent 流水线、fan-out/fan-in 与人工审批的生产系统
- 为工具调用加上授权、隔离与审批门禁
- 统一多模型 provider 路由与 fallback 配置

## 场景标签

`Agent 框架` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Build, run, govern, and observe multi-agent systems from one declarative stack: agents, tools, models, memory, sched
> L17: Orloj is the open-source full stack for developing and operating agentic systems.
> L84: |**Models**|`ModelEndpoint` resources route calls to OpenAI, Anthropic, AWS Bedrock, Azure OpenAI, Ollama, mock, an

## 星数曲线

```mermaid
xychart-beta
    title "OrlojHQ/orloj 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-28"]
    y-axis "stars" 123 --> 128
    line [124, 125, 124, 126, 127, 127]
```

2026-10-26 124 → 2026-11-28 127（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `d8b04295a7fb` · [字段定义](../../DATASET.md)*
