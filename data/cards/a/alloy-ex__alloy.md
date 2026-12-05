# alloy-ex/alloy

⭐ 94 · Elixir · MIT · 推送 2026-12-01 · [GitHub](https://github.com/alloy-ex/alloy) · [官网](https://alloylabs.dev) · 组织维护

**Elixir 开发者的极简 OTP 原生 agent 循环库**

面向 Elixir 开发者的 agent 循环库：提供消息发送、工具调用执行与循环完成的最小闭环，一行切换 6 个内置 provider（Anthropic、Gemini、OpenAI、Codex、xAI 及 OpenAICompat）。不包含会话、持久化、记忆、调度或 UI，这些交给宿主应用的 OTP 运行时；子 agent、MCP 挂载、并行工具执行以 recipe 形式给出。核心约 21,000 行、4 个强制运行时依赖（req/mint/jason/telemetry），支持流式事件、上下文压缩、结构化输出与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 provider 一行切换，OpenAICompat 兼容任意 OpenAI 兼容 API（Ollama、OpenRouter、DeepSeek 等）
- 统一 v1 流式事件（text_delta/thinking_delta/tool_call_delta 等）与跨 provider 便携 :reasoning 开关
- 默认开启的上下文压缩中间件：工具结果清理加摘要压缩
- 4 个强制运行时依赖的小型可审阅核心，约 21,000 行

## 适用场景

- 在 Elixir/OTP 应用中接入多个 LLM 并执行工具调用循环
- 用 BEAM 进程构建子 agent 与崩溃隔离的 agent 系统
- 对长对话做 token 预算控制与上下文压缩

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Alloy is the completion-tool-call loop and nothing else. Send messages to any LLM, execute tool calls, loop until d
> L25: Most agent frameworks try to be everything — sessions, memory, RAG, multi-agent orchestration, scheduling, UI. Allo
> L62: - **6 providers** — Anthropic, Gemini, OpenAI, Codex, xAI, and OpenAICompat (works with any OpenAI-compatible API: 

## 星数曲线

```mermaid
xychart-beta
    title "alloy-ex/alloy 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-04", "2026-12-05"]
    y-axis "stars" 90 --> 95
    line [92, 91, 92, 93, 94, 94]
```

2026-11-02 92 → 2026-12-05 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `72ebd729d742` · [字段定义](../../DATASET.md)*
