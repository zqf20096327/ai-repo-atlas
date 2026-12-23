# agenticenv/agent-sdk-go

⭐ 72 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/agenticenv/agent-sdk-go) · [官网](https://docs.agenticenv.ai/) · 组织维护

**Go 持久化 AI Agent 开发 SDK：崩溃后恢复执行**

面向 Go 开发者的开源 Agent SDK，用于构建可在进程崩溃后恢复状态、工具调用与执行循环的持久化 agent。默认以 durable-go 实现进程内零配置持久执行，可切换 Temporal 或 Restate 获得分布式执行；核心组件均为可插拔接口。提供多 LLM 接入、MCP/A2A、子 agent、人工审批、预算控制、护栏与 OpenTelemetry 可观测性，另附 agctl CLI 与示例应用。需 Go 1.26+；本地模式仅支持从起始重放事件流。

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

- 进程内持久执行零配置，可切换 Temporal/Restate 分布式运行
- 接入 OpenAI/Anthropic/Gemini/DeepSeek/Ollama 等并支持自定义 LLMClient
- 工具调用治理（allow/deny/step up）与可验证审计回执（AARM Core R1-R6）
- 每轮运行 token 与成本预算控制，超限可暂停或转人工审批

## 适用场景

- 构建崩溃重启后能从中断处继续的 Go AI agent
- 将 agent 执行扩展到多进程分布式部署
- 对工具调用实施审批、护栏与成本上限管控

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Build durable Go AI agents that pick up right where they left off.**
> L12: **Open-source Go SDK for building durable AI agents.** Runs in-process with crash-resilient execution via durable-g
> L22: - **LLM providers** — OpenAI, Anthropic, Gemini, DeepSeek, Ollama (local) + custom via `interfaces.LLMClient`

## 星数曲线

```mermaid
xychart-beta
    title "agenticenv/agent-sdk-go 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-23"]
    y-axis "stars" 67 --> 73
    line [68, 69, 70, 71, 72, 72]
```

2026-11-24 68 → 2026-12-23 72（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a20667c5a730` · [字段定义](../../DATASET.md)*
