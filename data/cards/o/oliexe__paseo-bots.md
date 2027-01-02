# oliexe/paseo-bots

⭐ 113 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护

**Paseo 应用内的个人 AI 机器人插件：配置指令、记忆与定时任务**

作为 Paseo 的插件运行，让用户在应用内创建并管理多个个人 bot：每个 bot 可配置指令、模型、权限与头像，具备 MEMORY.md 记忆与每日日志、cron/webhook 定时例程、Chief of Staff 团队分工、技能与 MCP 服务器按 bot 开关、Composio 连接应用接入。依赖宿主机上的 Paseo 0.18.0+ 与已配置的 agent provider；多机部署时记忆与技能不随 Host 设置迁移。UI 支持简体中文等语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bot 持久化 MEMORY.md 记忆与每日聊天日志
- Routines 支持 cron、固定间隔、一次性运行与本地 webhook
- 技能库与 MCP 服务器可从 GitHub、Claude Code、Claude Desktop、Cursor 导入
- /learn 将任务过程自动写成技能

## 适用场景

- 在 Paseo 侧边栏管理多个有独立记忆的个人 bot
- 设置定时例程自动执行简报或提醒
- 让多个 bot 组成团队分工处理请求
- 接入 Gmail/Slack/Notion 等外部应用让 bot 操作

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L40: Requires Paseo **0.18.0 or later** on the host and connected clients, with plugins enabled and an agent provider co

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 74 --> 116
    line [77, 78, 80, 82, 85, 89, 94, 97, 99, 101, 102, 104, 105, 107, 109, 110, 111, 113, 113]
```

2026-12-04 77 → 2027-01-02 113（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7eb5d5f76fff` · [字段定义](../../DATASET.md)*
