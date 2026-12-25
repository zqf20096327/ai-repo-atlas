# crisandrews/ClawCode

⭐ 65 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/crisandrews/ClawCode) · [官网](https://github.com/crisandrews/ClawCode#quick-setup) · 个人维护

**把 Claude Code 变成持久化 agent 的插件：记忆、人格、多渠道消息**

作为 Claude Code 插件安装，为其补充跨会话持久化能力：启动时通过生命周期钩子注入 SOUL.md/IDENTITY.md，会话中自动检索每日记忆文件（支持西英双语召回），夜间运行三阶段记忆巩固，并接入 WhatsApp、Telegram、Discord、iMessage、Slack 等消息渠道及浏览器 WebChat。与 harness 类方案（如 OpenClaw）不同，它运行在 Claude Code 插件系统内，不引入独立运行时与单独计费。需要 Node.js 22+；Windows 需在 WSL2 中运行 Claude Code。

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

- 四类生命周期钩子（SessionStart/PreCompact/Stop/SessionEnd）管理身份注入与记忆写入
- 夜间 Dreaming 三阶段巩固，按 6 个加权信号将重要记忆提升到长期存储
- WhatsApp/Telegram/Discord/iMessage/Slack 多渠道接入，每渠道为独立 MCP 服务器
- /agent:import 从 OpenClaw 导入人格、记忆、技能与 crons

## 适用场景

- 让 Claude Code 记住我的偏好、宠物名、过敏信息等长期上下文
- 通过 WhatsApp 或 Telegram 随时联系我自己的 agent
- 从 OpenClaw 迁移现有 agent 的人格与记忆
- 用 launchd/systemd 让 agent 24/7 运行并处理 webhook 事件

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L26: ClawCode is a plugin for Claude Code. Install it and Claude Code remembers you between sessions: your name, the age
> L36: ClawCode takes the other route. It extends Claude Code from inside as a plugin, so there's no separate runtime and 
> L43: - **Messaging channels** — WhatsApp, Telegram, Discord, iMessage, Slack via MCP plugins. Same agent, every channel,

## 星数曲线

```mermaid
xychart-beta
    title "crisandrews/ClawCode 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-26 64 → 2026-12-25 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3b2df278554a` · [字段定义](../../DATASET.md)*
