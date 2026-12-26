# oliexe/paseo-bots

⭐ 109 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护

**Paseo 的个人 AI bot 插件：配置记忆、例程与团队协作**

为 Paseo 宿主应用提供 Bots 功能的插件：每个 bot 可配置指令、模型、权限、`MEMORY.md` 记忆与每日聊天日志，支持 cron/间隔/一次性/webhook 例程、多 bot 团队（Chief of Staff 分派任务）、从 GitHub 导入技能与从 Claude Code/Claude Desktop/Cursor 导入 MCP 服务器、通过 Composio 连接 Gmail/Slack/Notion 等应用。安装需 Paseo 0.18.0+ 且已配置 agent provider；例程运行需 `paseo` CLI 在 PATH 上。UI 含简体中文、韩语、西班牙语。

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

- 每个 bot 具备记忆文件、每日日志与 /learn 把任务写成技能
- cron/间隔/一次性/webhook 例程调度与运行历史管理
- 多 bot 团队协作，Chief of Staff 接收请求并分派
- 从 GitHub 导入技能、从 Claude Code/Claude Desktop/Cursor 导入 MCP 服务器

## 适用场景

- 在 Paseo 里配置个人助理 bot 处理邮件分诊或研究任务
- 用定时例程生成每日简报或提醒
- 把多个 bot 组成团队分派复杂任务

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L40: Requires Paseo **0.18.0 or later** on the host and connected clients, with plugins enabled and an agent provider co

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 72 --> 112
    line [75, 76, 77, 78, 80, 82, 85, 89, 94, 97, 99, 101, 102, 104, 105, 107, 109]
```

2026-11-27 75 → 2026-12-26 109（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `05352f1791fb` · [字段定义](../../DATASET.md)*
