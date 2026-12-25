# JKHeadley/instar

⭐ 87 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JKHeadley/instar) · [官网](https://instar.sh) · 个人维护

**给已有 Claude Code/Codex 订阅的用户：带记忆与调度的持久 agent**

Instar 将对话式 AI 转为可长期协作的 agent：每个会话运行为真实的 Claude Code 或 Codex 进程，由服务器统一管理记忆（SQLite+FTS5、滚动摘要）、cron 任务调度、崩溃恢复与一致性审查。用户通过 Instar 应用、Telegram、Slack、WhatsApp、iMessage 或仪表盘交互。终端方式需 Node.js 22.13+ 及已登录订阅的 Claude Code/Codex/Gemini CLI；也提供 Mac 桌面应用。技能遵循 Agent Skills 开放标准。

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

- 会话为真实 Claude Code/Codex 进程，含原生工具、子代理、hooks 与技能
- 跨会话记忆（SQLite+FTS5、滚动摘要、上下文重注入）与承诺跟踪
- Cron 任务调度、崩溃自动恢复与多机加密同步（Ed25519/X25519）
- 15 个内置技能，遵循 Agent Skills 开放标准

## 适用场景

- 让 agent 记住跨会话的上下文并兑现承诺
- 通过 Telegram/Slack 与手机上的 agent 随时沟通
- 用 cron 调度让 agent 在你离开时持续工作
- 多台机器共享同一个 agent 与记忆

## 场景标签

`Agent 框架` `Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: Instar turns an AI you chat with into an agent that works with you over time. It remembers what you talked about la
> L64: Each session is a **real Claude Code or Codex process** with its native tools, sub-agents, hooks and skills. Not an
> L32: **Requirements (terminal):** Node.js 22.13+ · Claude Code, Codex or Gemini CLI signed in to your subscription

## 星数曲线

```mermaid
xychart-beta
    title "JKHeadley/instar 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-20", "2026-12-25"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-26 86 → 2026-12-25 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2e863e8cbcf3` · [字段定义](../../DATASET.md)*
