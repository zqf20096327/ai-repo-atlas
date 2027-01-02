# JKHeadley/instar

⭐ 88 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/JKHeadley/instar) · [官网](https://instar.sh) · 个人维护

**把 Claude Code/Codex 会话变成带记忆与调度的持久个人 agent**

Instar 是一个 agent 运行时：将已有的 Claude Code 或 Codex 订阅包装为持久运行的 agent 进程，提供会话监督、SQLite+FTS5 跨会话记忆、cron 任务调度、崩溃恢复、承诺跟踪与安全门控。用户通过 Instar 桌面/手机应用、Telegram、Slack、iMessage 或仪表盘与 agent 对话。每个会话是真实的 Claude Code/Codex 进程而非 API 包装。要求 Node.js 22.13+ 与已登录的 Claude Code、Codex 或 Gemini CLI 订阅；提供 Mac 安装包与 npx 启动。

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

- 跨会话持久记忆（SQLite + FTS5、滚动摘要、自动重注入）
- Cron 任务调度、崩溃恢复（Lifeline）与自动更新
- Telegram/Slack/iMessage/WhatsApp 多通道双向消息
- Coherence Gate 与安全门控：敏感操作需手机端批准

## 适用场景

- 让 agent 在我不在线时按计划执行任务并主动汇报
- 在 Telegram 上随时随地与同一个 agent 保持对话
- 让 agent 记住跨周的上下文并兑现承诺
- 多台电脑共享同一个 agent 与记忆

## 场景标签

`Agent 框架` `Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: Instar turns an AI you chat with into an agent that works with you over time. It remembers what you talked about la
> L64: Each session is a **real Claude Code or Codex process** with its native tools, sub-agents, hooks and skills. Not an

## 星数曲线

```mermaid
xychart-beta
    title "JKHeadley/instar 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 85 --> 89
    line [86, 87, 88, 88]
```

2026-12-04 86 → 2027-01-02 88（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ec79e9a6b3a7` · [字段定义](../../DATASET.md)*
