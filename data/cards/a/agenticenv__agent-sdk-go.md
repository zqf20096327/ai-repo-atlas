# agenticenv/agent-sdk-go

⭐ 70 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/agenticenv/agent-sdk-go) · [官网](https://docs.agenticenv.ai/) · 组织维护

**Go 语言 AI agent 持久化执行 SDK：崩溃后恢复运行**

面向 Go 开发者的 AI agent 构建框架：通过 durable-go 提供进程内崩溃恢复的持久化执行，可切换 Temporal/Restate 实现分布式执行。组件均为可插拔接口，支持多 LLM 接入、MCP 工具、A2A 协议、子 agent、人工审批、会话历史、记忆与 RAG、流式输出与 AG-UI 前端集成、预算控制、护栏与审计。提供 agctl CLI、参考应用与评测工具（Promptfoo/DeepEval）。需 Go 1.26+，分布式模式需额外部署 Temporal/Restate 服务。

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

- 进程内持久化执行，崩溃后恢复运行，分布式模式可选 Temporal/Restate
- 支持 OpenAI/Anthropic/Gemini/DeepSeek/Ollama 及自定义 LLM 接口
- A2A 协议：agent 可作为服务端暴露或作为工具调用远端 agent
- 预算控制与带签名审计回执的动作策略（allow/deny/modify/step up/defer）

## 适用场景

- 在 Go 中构建需要跨进程崩溃恢复的 agent 应用
- 通过 Temporal/Restate 做多进程分布式 agent 执行
- 给 agent 加人工审批、预算上限与工具调用治理
- 用 A2A 协议将 agent 暴露为服务或接入远端 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Open-source Go SDK for building durable AI agents.** Runs in-process with crash-resilient execution via durable-g
> L22: - **LLM providers** — OpenAI, Anthropic, Gemini, DeepSeek, Ollama (local) + custom via `interfaces.LLMClient`
> L39: - **Durable execution** — crash-resilient runs on every runtime; reconnect to active runs and resume event streams 

## 星数曲线

```mermaid
xychart-beta
    title "agenticenv/agent-sdk-go 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 60 --> 71
    line [62, 61, 63, 64, 66, 67, 68, 69, 70, 70]
```

2026-11-02 62 → 2026-12-05 70（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `899a260f8a17` · [字段定义](../../DATASET.md)*
