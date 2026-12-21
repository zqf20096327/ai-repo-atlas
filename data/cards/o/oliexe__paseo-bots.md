# oliexe/paseo-bots

⭐ 101 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护

**Paseo 的机器人插件：配置个人 AI 代理聊天与定时任务**

为 Paseo 应用提供多机器人功能：每个机器人可配置指令、模型、记忆（MEMORY.md）、技能与工具；支持 cron 定时例程、本地 webhook、由 Chief of Staff 统筹的机器人团队、从 GitHub 导入技能、从 Claude Code/Claude Desktop/Cursor 导入 MCP 服务器，以及接入 Composio 目录的应用（Gmail、Slack、Notion 等）。需宿主机安装 Paseo 0.18.0+ 且已配置 agent provider；通过 paseo plugin install 安装 npm 发布版或本地仓库检出。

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

- 机器人支持指令、模型、记忆与每日日志，/learn 可将任务总结为技能
- Routines 支持 cron、固定间隔、一次性运行与本地 webhook 触发
- 团队模式由 Chief of Staff 接收请求并分派给其他机器人
- MCP 服务器可从 Claude Code、Claude Desktop 或 Cursor 导入

## 适用场景

- 在 Paseo 中创建负责邮件分拣或调研的常驻机器人
- 用定时例程按计划自动运行机器人任务并汇总结果
- 把多个机器人组成团队，由主管机器人分派工作

## 场景标签

`聊天机器人` `工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L40: Requires Paseo **0.18.0 or later** on the host and connected clients, with plugins enabled and an agent provider co

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 66 --> 104
    line [69, 70, 74, 75, 76, 77, 78, 80, 82, 85, 89, 94, 97, 99, 101]
```

2026-11-22 69 → 2026-12-21 101（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d3d04fd74d69` · [字段定义](../../DATASET.md)*
