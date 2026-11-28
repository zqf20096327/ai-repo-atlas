# alloy-ex/alloy

⭐ 93 · Elixir · MIT · 推送 2026-11-27 · [GitHub](https://github.com/alloy-ex/alloy) · [官网](https://alloylabs.dev) · 个人维护

**Elixir 的模型无关 agent 循环库，处理 LLM 调用与工具执行**

面向 Elixir 开发者的最小 agent 循环库：发送消息到 LLM、执行工具调用、循环直至完成，一行代码切换 provider。定位为 harness 而非框架，只负责协议与循环（wire-format 转换、tool-call 循环、消息块规范化），不涉及会话、持久化、记忆、调度或 UI，这些交给应用层与 OTP 运行时。含 6 个 provider、4 个内置工具、统一流式事件、上下文压缩、中间件与遥测。4 个必需运行时依赖，约 21,000 行代码。通过 mix.exs 依赖安装，另提供 alloy_agent 附属库处理有监督 agent 进程。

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

- 6 个 provider 适配（Anthropic、Gemini、OpenAI、Codex、xAI、OpenAICompat）
- 4 个内置工具（read/write/edit/bash）与 inline 工具定义
- 统一 :reasoning 开关与版本化流式事件封套
- 上下文压缩：工具结果清理加摘要式压缩，可配置保留量

## 适用场景

- 在 Elixir/OTP 应用中接入 LLM 工具调用循环
- 以子 agent 方案在 BEAM 上实现多 agent 协作
- 需要跨多个 LLM provider 可移植的推理与结构化输出代码

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Minimal, OTP-native agent loop for Elixir.**
> L10: Alloy is the completion-tool-call loop and nothing else. Send messages to any LLM, execute tool calls, loop until d
> L12: Alloy is a harness, not a framework. Four runtime dependencies, ~21,000 lines — small enough to inspect end-to-end,

## 星数曲线

```mermaid
xychart-beta
    title "alloy-ex/alloy 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-28"]
    y-axis "stars" 90 --> 94
    line [91, 92, 91, 92, 93, 93]
```

2026-10-26 91 → 2026-11-28 93（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `e4711fd2272c` · [字段定义](../../DATASET.md)*
