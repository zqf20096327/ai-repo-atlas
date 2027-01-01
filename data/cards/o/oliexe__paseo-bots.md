# oliexe/paseo-bots

⭐ 113 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护 · 中文 README

**Paseo 插件：托管可配置的持久化 AI 机器人团队**

为 Paseo 应用提供 Bots 功能的插件：为每个机器人配置指令、模型、记忆、技能与工具，支持 cron/webhook 例行任务、多机器人团队协作（Chief of Staff 分派）、/learn 将任务沉淀为技能、MCP 服务器导入与 Composio 应用接入。机器人运行在标准 Paseo 应用中，无需自定义构建。安装要求 Paseo 0.18.0+ 及已配置的 agent provider，例行任务需要宿主机 PATH 中有 paseo CLI。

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

- 每个机器人独立维护 MEMORY.md 记忆与每日聊天日志
- cron/interval/一次性/webhook 四种例行任务调度与时区支持
- 技能与 MCP 服务器可从 GitHub、Claude Code、Claude Desktop、Cursor 导入
- 团队模式：请求由 Chief of Staff 分派给成员机器人

## 适用场景

- 在 Paseo 中创建邮件分诊或研究助理等角色机器人并长期对话
- 用例行任务定时运行提示并汇总结果
- 把多个机器人组成团队协作完成请求
- 通过 Composio 让机器人操作 Gmail、Slack、Notion 等应用

## 场景标签

`聊天机器人` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L40: Requires Paseo **0.18.0 or later** on the host and connected clients, with plugins enabled and an agent provider co
> L13: |**Routines**|Cron schedules with time zones, fixed intervals, one-time runs and local webhooks. Manage run history

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 74 --> 116
    line [77, 78, 80, 82, 85, 89, 94, 97, 99, 101, 102, 104, 105, 107, 109, 110, 111, 113]
```

2026-12-03 77 → 2027-01-01 113（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `07bc4580f2a0` · [字段定义](../../DATASET.md)*
