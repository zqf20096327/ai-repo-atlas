# agentscope-ai/agentscope-go

⭐ 99 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agentscope-ai/agentscope-go) · 组织维护

**Go 库：用 agent、工具与多 agent 工作流构建 LLM 应用**

AgentScope Go 是面向 Go 语言的 agent 框架库，实现 AgentScope 核心概念（接口、context、channel），可嵌入服务或命令行程序。提供工具调用（含并发上限控制）、pipeline/消息路由/leader-worker 团队等多 agent 协作、记忆与检索中间件、HTTP 服务与浏览器 UI、trace 记录与评测。附 70 余个示例覆盖流式输出、MCP/A2A、边缘部署、快照回滚等。要求 Go 1.26.12+，模型能力依赖所选 provider 与模型。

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

- 工具调用支持人工确认与并发上限（WithToolConcurrencyLimit）
- 多 agent 协作：pipeline、消息路由、leader/worker 团队、MsgHub
- 11 家模型 provider 适配器与流式输出（ChatStream/ReplyStream）
- 70+ 示例：MCP、A2A、边缘部署、RAG、评测与负载测试

## 适用场景

- 在 Go 服务中构建带工具调用与人工确认的助手
- 编排多 agent 工作流（pipeline、团队协作）
- 通过 MCP/A2A 集成外部工具与其他 agent
- 本地/边缘设备上部署云端-本地混合 agent 应用

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: AgentScope Go is a Go library for building LLM applications with agents, tools
> L23: - **Multi-agent workflows:** coordinate agents with pipelines, message routing

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/agentscope-go 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 85 --> 100
    line [86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 99]
```

2026-12-04 86 → 2027-01-02 99（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d9d3565fa260` · [字段定义](../../DATASET.md)*
