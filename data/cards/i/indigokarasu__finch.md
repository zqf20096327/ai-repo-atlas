# indigokarasu/finch

⭐ 32 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/indigokarasu/finch) · [官网](https://github.com/indigokarasu/ocas-finch) · 个人维护

**给 AI agent 的自我改进技能：从会话历史提炼规则**

Finch 是一个面向 AI agent 的 self-improvement 技能：读取用户的会话历史，检测其中的纠正、突破与行为模式，将纠正以用户原话为证据整理成规则提案，并在控制记忆体积的同时保留规则。同一技能适配 Hermes、Claude Code、Claude Duet、Muse Code 和 Muse app 五个平台，各平台利用各自的记忆与调度机制实现六项一致的结果。支持通过 cron 独立运行；不执行任务、不读取邮件日历、不自行修改其他技能。开发侧提供 Python 单元测试与 PII 检查脚本，核心 finch.py 仅用 Python 3.9+ 标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从会话历史检测纠正、突破与行为模式并生成规则提案
- 规则以用户原话为证据，需用户确认
- 同一技能适配 Hermes、Claude Code、Claude Duet、Muse Code、Muse app 五个平台
- finch.py 仅依赖 Python 3.9+ 标准库

## 适用场景

- 让 agent 在后续会话中持续遵循用户曾给出的纠正
- 控制 agent 记忆体积，避免规则被挤占丢失
- 通过 cron 让规则审查在无人值守下定期运行

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Finch, a self-improvement skill for AI agents
> L7: One skill for **Hermes**, **Claude Code**, **Claude Duet**, **Muse Code** and the **Muse app**. You get the same six

## 星数曲线

```mermaid
xychart-beta
    title "indigokarasu/finch 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-03 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `97dcf13e1c96` · [字段定义](../../DATASET.md)*
