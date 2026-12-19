# oliexe/paseo-bots

⭐ 97 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护

**给 Paseo 添加个人 AI 机器人团队的插件：聊天、记忆与定时任务**

Paseo 的插件，在其界面内提供五个机器人的创建与管理：每个机器人可配置指令、模型与供应商、审批模式，维护 MEMORY.md 记忆与每日日志；支持 cron/间隔/一次性/webhook 的定时例程、由 Chief of Staff 分派任务的机器人团队、按机器人启用的技能与 MCP 工具库，以及来自 Composio 目录的联网应用。通过 paseo plugin install 安装，需要 Paseo 0.18.0 及已配置的 agent provider；例程运行依赖主机上的 paseo CLI。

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

- 机器人维护 MEMORY.md 记忆与每日聊天日志
- cron/间隔/一次性/webhook 定时例程与运行历史管理
- 团队机制：Chief of Staff 接收请求并分派给其他机器人
- 从 GitHub 导入技能，从 Claude Code/Claude Desktop/Cursor 导入 MCP 服务器

## 适用场景

- 让机器人按 cron 定时执行研究或邮件分拣例程
- 组建机器人团队分派任务并汇总结果
- 给机器人接入 Gmail/Slack/Notion 等 Composio 应用

## 场景标签

`聊天机器人` `Agent 记忆` `工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L13: |**Routines**|Cron schedules with time zones, fixed intervals, one-time runs and local webhooks. Manage run history

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 64 --> 100
    line [67, 69, 70, 74, 75, 76, 77, 78, 80, 82, 85, 89, 94, 97]
```

2026-11-20 67 → 2026-12-19 97（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0dabb84c3c8f` · [字段定义](../../DATASET.md)*
