# agentscope-ai/agentscope-go

⭐ 97 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/agentscope-ai/agentscope-go) · 组织维护 · 中文 README

**Go 库：以 agent 构建多智能体 LLM 应用**

AgentScope 的 Go 语言实现，提供面向 agent 的编程接口：模型调用接入 Go 函数工具、pipeline/消息路由/leader-worker 多 agent 协作、检索与记忆中间件、HTTP 服务与浏览器 UI、运行记录与评测、tracing、MCP 与 A2A 通信、沙箱与权限检查、工作区快照/恢复。以 Go 库形式嵌入服务或命令行程序，需 Go 1.26.12+ 构建，示例需 Anthropic API key。各包稳定性不一，部分接口为实验性。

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

- 工具调用 agent：模型调用绑定 Go 函数，支持并发上限与人工确认
- 多 agent 协作：pipeline、消息路由、leader/worker 团队、MsgHub
- 11 家模型适配器（OpenAI/Anthropic/DashScope/DeepSeek/Ollama 等）与流式输出
- MCP 工具发现、A2A HTTP 通信、tracing、评测与沙箱/权限机制

## 适用场景

- 在 Go 服务中嵌入带工具调用与记忆的 agent
- 编排多 agent 工作流并做消息路由与团队协作
- 部署 agent HTTP 服务或浏览器 UI 并评测运行

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: AgentScope Go is a Go library for building LLM applications with agents, tools
> L23: - **Multi-agent workflows:** coordinate agents with pipelines, message routing

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/agentscope-go 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 85 --> 98
    line [86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 97]
```

2026-11-30 86 → 2026-12-29 97（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `edf69f60c0d4` · [字段定义](../../DATASET.md)*
