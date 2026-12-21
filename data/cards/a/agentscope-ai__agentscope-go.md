# agentscope-ai/agentscope-go

⭐ 93 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/agentscope-ai/agentscope-go) · 组织维护

**Go 语言的 LLM agent 与多 agent 工作流开发库**

AgentScope Go 是一个 Go 库，用于构建带 agent、工具和多 agent 工作流的 LLM 应用，通过 Go 的接口、context 与 channel 实现 AgentScope 核心概念，可嵌入服务或命令行程序。能力覆盖工具调用（含并发限制、权限确认）、pipeline/消息路由/leader-worker 团队等多 agent 协调、记忆与检索中间件、流式输出、追踪、评测与沙箱。快速开始需 Go 1.26.12+ 及 Anthropic API key；各包稳定性不一，部分接口标记为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用 agent：Go 函数接入、权限确认、有界工具并发调度
- 多 agent 协调：pipeline、消息路由、TeamPipeline 与 leader/worker 团队
- 11+ 模型适配器：OpenAI、Anthropic、DashScope、DeepSeek、Ollama、Zhipu 等
- 记忆/检索中间件、追踪（含 OTLP）、评测与 RunJSONL 回放

## 适用场景

- 在 Go 服务中嵌入带工具调用与权限确认的 LLM 助手
- 构建多 agent 对话、pipeline 或 leader/worker 团队协作流程
- 通过 HTTP 服务或内嵌浏览器 UI 暴露 agent 能力
- 在边缘设备上以 Ollama 本地模型做云边路由实验

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: AgentScope Go is a Go library for building LLM applications with agents, tools
> L23: - **Multi-agent workflows:** coordinate agents with pipelines, message routing

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/agentscope-go 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 81 --> 94
    line [82, 83, 85, 86, 87, 88, 89, 90, 91, 92, 93, 93]
```

2026-11-22 82 → 2026-12-21 93（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dfe3f5f19976` · [字段定义](../../DATASET.md)*
