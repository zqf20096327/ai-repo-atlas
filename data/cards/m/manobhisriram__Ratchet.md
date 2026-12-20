# manobhisriram/Ratchet

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/manobhisriram/Ratchet) · [官网](https://manobhisriram.github.io/Ratchet/) · 个人维护

**给执行真实操作的 AI agent 提供崩溃安全运行时与自我改进闭环**

面向调用真实工具（退款、发邮件、权限授予等）的 AI agent 的 Python 运行时：通过 SQLite 持久日志与效果账本记录每次模型/工具调用，崩溃后从日志恢复且不重复已完成步骤，不可逆调用无法确认时转交人工。另含改进闭环：从失败中挖掘问题，生成声明式 harness spec 的候选修改，经策略 linter、回归检查、显著性检验三道门与人工批准后应用。支持 Anthropic/OpenAI/Gemini API 与本地 Ollama 模型，观测通过 OpenTelemetry 导出，Apache-2.0 许可。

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

- 持久日志 + 效果账本：幂等键防重复不可逆操作，崩溃后从日志恢复
- 改进闭环仅修改 YAML harness spec，经三道自动门与人工批准后才应用
- record/replay 沙箱验证候选修改，硬性拒绝真实工具调用
- 支持 OpenTelemetry GenAI span 及 Langfuse/Phoenix/OTLP 导出，traces 中脱敏

## 适用场景

- 为执行退款、重置密码等真实操作的客服 agent 提供崩溃恢复
- 评估 agent 在注入故障下的重复操作与恢复率
- 在沙箱中安全迭代 agent 的指令与策略规则

## 场景标签

`LLM 可观测性` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A crash-safe runtime for tool-using AI agents that improves its own harness from failures, safely.**
> L17: Ratchet fixes the first with a **durable journal and an effect ledger**. Every model and tool call is journaled bef

## 星数曲线

```mermaid
xychart-beta
    title "manobhisriram/Ratchet 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-20"]
    y-axis "stars" 11 --> 20
    line [12, 13, 18, 19, 19]
```

2026-12-09 12 → 2026-12-20 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9d58533fc6a3` · [字段定义](../../DATASET.md)*
