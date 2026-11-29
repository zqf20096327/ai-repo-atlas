# oliexe/paseo-bots

⭐ 76 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护

**Paseo 的个人 AI 机器人插件：配置指令、模型、记忆与定时任务**

为 Paseo 应用提供的机器人插件：用户为每个机器人配置指令、模型提供商、头像、审批模式，机器人通过 MEMORY.md 与每日日志维护记忆，支持带时区的 cron 例程与 webhook 触发、多机器人团队协作（Chief of Staff 分派任务）、从 GitHub 与 Claude Code/Cursor 导入技能与 MCP 服务器，以及接入 Composio 目录的应用（Gmail、Slack、Notion）。运行于标准 Paseo 应用，无需自定义构建，宿主需 Paseo 0.16.0+ 且已配置 agent 提供商。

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

- 每个机器人维护 MEMORY.md 记忆与每日聊天日志
- Cron/固定间隔/webhook 例程，支持运行历史与中断控制
- 机器人团队由 Chief of Staff 分派任务，支持 ask_bot 委派
- 内置像素/现代/轨道头像生成器，无需图像服务或 API key

## 适用场景

- 用不同角色的机器人处理邮件分拣、研究等例行任务
- 定时执行带时区的自动化例程并汇总结果到指定聊天
- 让机器人之间互相委派任务并在团队中协作

## 场景标签

`聊天机器人` `工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L11: |**Bots**|Instructions, provider and model, host, approval mode and an avatar. Start blank or from a role such as E
> L13: |**Routines**|Cron schedules with time zones, fixed intervals, one-time runs and local webhooks. Manage run history

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 45 --> 78
    line [50, 51, 52, 54, 56, 47, 61, 62, 64, 66, 67, 69, 70, 74, 75, 76, 76]
```

2026-10-27 50 → 2026-11-29 76（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0cdb6fb8fc2a` · [字段定义](../../DATASET.md)*
