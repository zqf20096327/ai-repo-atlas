# robbin/wanda

⭐ 149 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/robbin/wanda) · [官网](https://wandabot.app) · 个人维护 · 中文 README

**本地个人 AI Bot 中枢：让 agent CLI 通过 Telegram/Paseo 记住你**

以 Node.js 构建的本地 Personal Bot hub，自身不实现 agent 循环，而是接入 Google Antigravity CLI、Claude Code、Codex CLI 或 Pi Agent 作为后端，通过 Telegram（Bot Mode）与 Paseo（Agent Mode）交互。核心机制是 ~/.wanda 下的四层个人资产结构（USER.md、BOT.md、主题记忆、知识库）与 SQLite FTS5 历史检索，并提供技能生命周期、cron 任务、多 bot 共享基座。要求常开 macOS/Linux 机器、Node.js ≥ 24 及已认证的本地 agent CLI 与 Telegram 账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层记忆结构 + SQLite FTS5 历史召回（wanda-brain MCP）
- 可切换 agy / Claude Code / Codex / Pi 四种 agent CLI 后端
- Telegram Bot Mode 与 Paseo Agent Mode 共享同一 brain
- 技能提议/审批/回滚的自治技能生命周期与 cron 任务管理

## 适用场景

- 在 Telegram 私聊里驱动本地 agent 并保留长期记忆
- 桌面 Paseo 会话与手机 Telegram 共用同一份个人数据资产
- 让 bot 定时执行任务并按需增删 cron 作业
- 搭建多个独立 bot 并共享技能与 USER.md

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L34: Wanda does not spend energy building UI/UX or reinventing an agent loop. It sits cleanly in the middle—powered by t
> L47: - Bottom layer (`agy` / `claude` / `codex` / `pi`): model auth, subscriptions, tool execution, MCP, and general ski

## 星数曲线

```mermaid
xychart-beta
    title "robbin/wanda 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 136 --> 150
    line [137, 140, 142, 143, 146, 149, 149]
```

2026-12-23 137 → 2027-01-02 149（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `610c3b60fe2b` · [字段定义](../../DATASET.md)*
