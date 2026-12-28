# JKHeadley/instar

⭐ 87 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/JKHeadley/instar) · [官网](https://instar.sh) · 个人维护

**为个人运行持久化 Claude Code agent 的管理运行时**

Instar 把用户已有的 Claude Code/Codex/Gemini CLI 订阅变成可长期协作的持久 agent：每个会话是真实的 Claude Code 或 Codex 进程，服务器层负责监督记忆（SQLite+FTS5）、cron 调度、崩溃恢复、承诺跟踪与一致性审查（Coherence Gate）。用户可通过 Instar 应用、Telegram、Slack、iMessage、WhatsApp 或仪表盘与 agent 对话。终端方式需 Node.js 22.13+，也提供 Mac 应用免终端安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话为真实 Claude Code/Codex 进程，带原生工具、子代理与技能
- 跨会话记忆：SQLite+FTS5、滚动摘要与上下文自动重注入
- Cron 调度、崩溃自动恢复（Lifeline）与承诺跟踪
- 支持 Telegram/Slack/iMessage/WhatsApp 多通道双向消息

## 适用场景

- 让一个了解我历史决策的 agent 长期与我协作
- 通过 Telegram 在手机上随时与我的 agent 沟通
- 给 agent 安排定时任务并跟踪其承诺完成情况

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Instar turns an AI you chat with into an agent that works with you over time. It remembers what you talked about la
> L64: Each session is a **real Claude Code or Codex process** with its native tools, sub-agents, hooks and skills. Not an
> L98: |**Lifeline**|Persistent supervisor. Detects crashes, auto-recovers, queues messages, version-skew handling (v1.1.3

## 星数曲线

```mermaid
xychart-beta
    title "JKHeadley/instar 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-20", "2026-12-28"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-29 86 → 2026-12-28 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `73c9d84085b4` · [字段定义](../../DATASET.md)*
