# agentscope-ai/agentscope-go

⭐ 86 · Go · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/agentscope-ai/agentscope-go) · 组织维护 · 中文 README

**给 Go 开发者提供的构建 LLM Agent 应用的库**

AgentScope Go 是一个 Go 语言库，用于以 Agent、工具与多 Agent 工作流的方式构建 LLM 应用，通过 Go 的接口、context 与 channel 实现 AgentScope 核心概念，可嵌入服务或命令行程序。支持工具调用确认、消息路由与 leader/worker 团队、记忆/检索中间件、流式输出、追踪与评测。安装需 Go 1.25+ 与模型 API key；各包稳定性不同，部分接口为实验性；权限检查不提供完整进程/网络隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 OpenAI、Anthropic、DashScope、DeepSeek、Ollama、MiniMax 等 10 家模型的适配器
- 提供 pipeline、消息路由与 leader/worker 团队等多 Agent 协作机制
- 支持流式输出、中间件、长期记忆、RAG、MCP 工具调用与 A2A 通信
- 提供 70+ 官方示例，覆盖评测、追踪、护栏、成本上限与边端部署

## 适用场景

- 在 Go 服务中构建工具调用助手并请求人工确认
- 编排多 Agent 工作流与团队协作
- 为 LLM 应用接入记忆、RAG 与追踪评测

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: AgentScope Go is a Go library for building LLM applications with agents, tools
> L23: - **Multi-agent workflows:** coordinate agents with pipelines, message routing
> L80: Adapters are available for **OpenAI** (Chat Completions and Responses),

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/agentscope-go 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 64 --> 88
    line [66, 68, 66, 73, 76, 78, 79, 80, 82, 83, 85, 86, 86]
```

2026-10-27 66 → 2026-11-29 86（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `747d81f119e2` · [字段定义](../../DATASET.md)*
