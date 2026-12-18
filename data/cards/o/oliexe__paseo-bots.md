# oliexe/paseo-bots

⭐ 94 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护 · 中文 README

**Paseo 平台的机器人插件：可配置指令/模型/记忆的常驻 AI 协作者**

面向 Paseo 主机环境的插件，安装后在应用内提供五个可交互的 AI 机器人：每个机器人可配置指令、提供商与模型、审批模式，维护自己的 MEMORY.md 记忆与每日聊天日志；支持 cron/间隔/webhook 定时例程、由 Chief of Staff 分派任务的机器人团队、按机器人启用的技能库与 MCP 服务器、Composio 目录中的应用连接（Gmail/Slack/Notion 等）。机器人聊天运行在后台工作区。要求主机与客户端运行 Paseo 0.18.0 以上并已配置 agent provider；例程运行需主机 PATH 中有 paseo CLI。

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

- 每个机器人独立的 MEMORY.md 记忆、每日日志与 /learn 技能沉淀机制
- cron/间隔/一次性/webhook 四类例程调度，含运行历史与暂停管理
- 带 Chief of Staff 分派机制的机器人团队，支持团队文件导入导出
- 从 GitHub 导入技能、从 Claude Code/Claude Desktop/Cursor 导入 MCP 服务器

## 适用场景

- 在 Paseo 里给不同任务各配一个带专属指令和记忆的机器人
- 用 cron 例程定时让机器人执行研究或邮件分拣类任务
- 把多个机器人组队，由 lead 拆解并分派请求

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L40: Requires Paseo **0.18.0 or later** on the host and connected clients, with plugins enabled and an agent provider co

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 64 --> 96
    line [66, 67, 69, 70, 74, 75, 76, 77, 78, 80, 82, 85, 89, 94]
```

2026-11-19 66 → 2026-12-18 94（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `738bff5e3078` · [字段定义](../../DATASET.md)*
