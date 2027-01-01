# agentscope-ai/agentscope-go

⭐ 99 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agentscope-ai/agentscope-go) · 组织维护

**Golang 库：面向 agent 编程构建 LLM 应用**

AgentScope Go 是一个用 Go 构建基于 agent、工具与多 agent 工作流的 LLM 应用的库，通过 Go 接口、context 与 channel 实现 AgentScope 核心概念，可嵌入服务或命令行程序。提供工具调用与执行确认、pipeline/消息路由/leader-worker 团队等多 agent 协调、记忆与检索中间件、HTTP 服务与浏览器 UI、trace 记录与评测。内置沙箱、工作区快照/恢复、权限检查等机制；README 提示非核心包含实验性接口，权限检查不提供完整进程/网络/资源隔离。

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

- 多 provider 适配器：OpenAI/Anthropic/DashScope/DeepSeek/Gemini/Ollama 等 11 个
- 多 agent 协调：pipeline、消息路由、leader/worker 团队与实验性 TeamPipeline
- 记忆、RAG、MCP 工具发现、A2A HTTP 通信、tracing 与评测示例
- 工作区快照/Diff/Restore 与沙箱策略、审计日志

## 适用场景

- 用 Go 构建可调用工具、带确认机制的 assistant
- 编排多 agent 工作流或 agent 团队协作
- 部署云边协同或本地模型（Ollama）的 agent 服务
- 为 agent 应用接入 HTTP/SSE 服务与评测、负载测试

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: AgentScope Go is a Go library for building LLM applications with agents, tools
> L12: and multi-agent workflows. It implements the core concepts of

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/agentscope-go 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 85 --> 100
    line [86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 99]
```

2026-12-03 86 → 2027-01-01 99（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `91b6c9dbadef` · [字段定义](../../DATASET.md)*
