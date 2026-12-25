# manobhisriram/Ratchet

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/manobhisriram/Ratchet) · [官网](https://manobhisriram.github.io/Ratchet/) · 个人维护

**给工具型 AI agent 提供崩溃安全运行时与自我改进的框架**

Ratchet 是一个 Python 编写的 agent 运行时框架：通过 SQLite 日志与效果账本记录每次模型和工具调用，配合确定性幂等键，使进程崩溃或 API 故障后能从日志恢复且不重复已完成的不可逆操作；无法确认时升级给人工。它还提供改进循环：从失败中提出对声明式 harness spec（YAML）的修改建议，经策略 linter、回归检查与显著性检验三道自动门控，并需人工批准后才能应用。支持 Claude/OpenAI/Gemini API 与本地 Ollama 模型。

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

- SQLite 日志与效果账本实现崩溃后恢复，幂等键避免重复不可逆操作
- 改进循环只修改 YAML harness spec，经三道自动门控加人工批准
- 支持 Anthropic/OpenAI/Gemini API 与本地 Ollama 模型
- replay sandbox 在录音回放上验证候选修改，拒绝真实工具调用

## 适用场景

- 执行退款、邮件、权限授予等真实操作的 agent 需要故障恢复保障
- 在不重复已完成动作的前提下恢复中断的 agent 运行
- 通过评估门控安全地迭代改进 agent 的指令与策略

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A crash-safe runtime for tool-using AI agents that improves its own harness from failures, safely.**
> L17: Ratchet fixes the first with a **durable journal and an effect ledger**. Every model and tool call is journaled bef
> L19: It fixes the second with an **improvement loop that only moves forward**. It mines failures, proposes changes to a 

## 星数曲线

```mermaid
xychart-beta
    title "manobhisriram/Ratchet 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-25"]
    y-axis "stars" 11 --> 20
    line [12, 13, 18, 19, 19]
```

2026-12-09 12 → 2026-12-25 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f01336002151` · [字段定义](../../DATASET.md)*
