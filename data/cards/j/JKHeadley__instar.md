# JKHeadley/instar

⭐ 87 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/JKHeadley/instar) · [官网](https://instar.sh) · 个人维护

**把对话 AI 变为跨会话持续运行的个人 agent，带调度与记忆**

Instar 将 Claude Code/Codex 等已有订阅封装为持久化 agent 运行时：每个会话是真实的 Claude Code/Codex 进程，服务器层负责 SQLite+FTS5 记忆、cron 任务调度、崩溃恢复、承诺跟踪与多层安全门。用户可通过手机/桌面应用、Telegram、Slack、WhatsApp、iMessage 与 agent 对话。终端路径要求 Node.js 22.13+ 并已登录 Claude Code/Codex/Gemini CLI 订阅；也提供无需终端的 Mac 应用。以 npm 包分发，TypeScript 编写。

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

- SQLite+FTS5 跨会话记忆与滚动摘要、上下文自动重注入
- Cron 任务调度器，带优先级、模型分层与配额感知
- Telegram/Slack/WhatsApp/iMessage 多通道双向消息
- 持久化监督器 Lifeline 与 Coherence Gate 响应审查

## 适用场景

- 让 agent 在我离开时继续执行定时任务并事后汇报
- 希望 agent 记住上周对话、不推翻自己的历史决定
- 通过 Telegram 手机端随时与自己的 agent 沟通

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: Instar turns an AI you chat with into an agent that works with you over time. It remembers what you talked about la
> L64: Each session is a **real Claude Code or Codex process** with its native tools, sub-agents, hooks and skills. Not an
> L93: |**Job Scheduler**|Cron-based tasks with priority levels, model tiering, and quota awareness|→|

## 星数曲线

```mermaid
xychart-beta
    title "JKHeadley/instar 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-20", "2026-12-27"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-28 86 → 2026-12-27 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `389a6c7074cb` · [字段定义](../../DATASET.md)*
