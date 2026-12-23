# manobhisriram/Ratchet

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/manobhisriram/Ratchet) · [官网](https://manobhisriram.github.io/Ratchet/) · 个人维护

**工具调用 AI agent 的崩溃安全运行时与改进循环**

Ratchet 是一个 Python 运行时，为执行真实操作（退款、邮件、密码重置等）的 AI agent 提供持久化 journal 与 effect ledger：每次模型与工具调用前后记录日志，副作用携带确定性幂等键，崩溃后从 journal 恢复而不重复已完成的不可逆操作，无法确认时转交人工。同时提供改进循环：从失败中挖掘问题、对声明式 YAML harness spec 提出修改、经策略 linter、回归检查与显著性检验三道门控并在人工批准后应用。带 CLI、评测（pass@k/pass^k 与置信区间）与回放沙箱。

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

- SQLite journal 与 effect ledger，崩溃恢复零重复不可逆操作
- spec 级改进循环：三道自动门控 + 人工批准
- CLI 评测（pass@k、pass^k、95% 置信区间）与回放沙箱
- 支持接入 Anthropic/OpenAI/Gemini 与 Ollama 本地模型

## 适用场景

- 为执行退款、密码重置等真实操作的 agent 防止崩溃后重复执行
- 对 agent harness 配置做迭代改进并验证不引入回归
- 用本地 Ollama 模型离线跑 agent 评测与演示

## 场景标签

`模型评测` `Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A crash-safe runtime for tool-using AI agents that improves its own harness from failures, safely.**
> L17: Ratchet fixes the first with a **durable journal and an effect ledger**. Every model and tool call is journaled bef
> L106: uv run ratchet run --task sd-001-simple               # one journaled run

## 星数曲线

```mermaid
xychart-beta
    title "manobhisriram/Ratchet 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-23"]
    y-axis "stars" 11 --> 20
    line [12, 13, 18, 19, 19]
```

2026-12-09 12 → 2026-12-23 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b1aa37f365c1` · [字段定义](../../DATASET.md)*
