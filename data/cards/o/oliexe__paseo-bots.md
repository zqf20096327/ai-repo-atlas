# oliexe/paseo-bots

⭐ 107 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护 · 中文 README

**Paseo 的机器人插件：为个人配置带记忆与例程的 AI 机器人**

为 Paseo 平台提供的插件，在应用内添加五个机器人：每个机器人可配置指令、模型、权限、头像，并维护 MEMORY.md 记忆与每日聊天日志。支持 cron/webhook 例程调度、由 Chief of Staff 分派任务的机器人团队、从 GitHub 导入技能、从 Claude Code/Claude Desktop/Cursor 导入 MCP 服务器、接入 Composio 目录中的应用。安装要求主机运行 Paseo 0.18.0+ 且已配置 agent provider，通过 paseo plugin install 或 npm 发布版安装。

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

- 每个机器人独立维护 MEMORY.md 记忆与每日日志
- Cron/间隔/一次性/webhook 例程调度与运行历史管理
- 机器人团队由 Chief of Staff 接收请求并分派
- 从 GitHub 导入技能，/learn 将任务写为技能

## 适用场景

- 给机器人设定指令让它处理邮件分类或研究任务
- 用例程定时跑提示词并把结果汇总到一处
- 组一个多机器人团队让负责人分派子任务

## 场景标签

`聊天机器人` `Agent 记忆` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L11: |**Bots**|Instructions, provider and model, host, approval mode and an avatar. Start blank or from a role such as E
> L40: Requires Paseo **0.18.0 or later** on the host and connected clients, with plugins enabled and an agent provider co

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 71 --> 108
    line [74, 75, 76, 77, 78, 80, 82, 85, 89, 94, 97, 99, 101, 102, 104, 105]
```

2026-11-25 74 → 2026-12-24 105（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5b77b1a1bc94` · [字段定义](../../DATASET.md)*
