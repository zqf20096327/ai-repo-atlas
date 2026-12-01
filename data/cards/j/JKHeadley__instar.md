# JKHeadley/instar

⭐ 86 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/JKHeadley/instar) · [官网](https://instar.sh) · 个人维护

**为个人提供带调度、记忆与 Telegram 接入的持久化 Claude Code agent**

Instar 将用户已有的 Claude Code / Codex / Gemini CLI 订阅包装为可长期运行的 agent 进程：每个会话是真实的 Claude Code 或 Codex 进程而非 API 封装。系统由服务器统一监督，提供基于 SQLite+FTS5 的跨会话记忆、cron 任务调度、崩溃自动恢复（Lifeline）、承诺追踪、LLM 审查的 Coherence Gate 与分层安全门。用户可从 Mac/iPhone 应用、Telegram、Slack、WhatsApp、iMessage 或 dashboard 与 agent 对话。终端运行需 Node.js 20+。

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

- 每个会话为真实 Claude Code/Codex 进程，支持子代理、hooks 与 skills
- 跨会话持久记忆（SQLite+FTS5、滚动摘要、上下文重注入）
- 多渠道双向通信：Telegram、Slack、WhatsApp、iMessage
- Cron 任务调度、崩溃恢复与安全门/一致性审查机制

## 适用场景

- 让个人 agent 跨会话记住约定并自主跟进任务
- 通过手机 Telegram 随时与家中持续运行的 agent 对话
- 为 agent 配置定时任务与崩溃自动恢复
- 在多台机器间同步同一个 agent 与其记忆

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: Instar turns an AI you chat with into an agent that works with you over time. It remembers what you talked about la
> L64: Each session is a **real Claude Code or Codex process** with its native tools, sub-agents, hooks and skills. Not an
> L117: |**Cross-framework portability**|First-class Codex CLI support via `instar setup --framework codex-cli`. Codex-onl

## 星数曲线

```mermaid
xychart-beta
    title "JKHeadley/instar 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 83 --> 87
    line [84, 85, 84, 86, 86]
```

2026-10-29 84 → 2026-12-01 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4f9e57e725d6` · [字段定义](../../DATASET.md)*
