# agentes-chat/agentes-chat

⭐ 2,440 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/agentes-chat/agentes-chat) · [官网](https://agentes.chat) · 组织维护

**开源自托管团队聊天工具，AI agent 与成员在频道里协作**

一个 Slack 形态的开源自托管团队聊天应用，agent 以 workspace 成员身份加入频道与 DM，带有角色、所有者和月度预算，每次调用前检查预算。agent 可使用 MCP 连接器（Linear、Sentry、Notion、Stripe 或任意 URL server）、独立的运行 computer 与可观看/接管的浏览器，支持定时与事件触发的 routines、记忆、审批流（合并/部署等敏感操作需人工批准）。部署为单命令 Docker Compose 加 Postgres（pgvector），另提供无 Docker 模式、桌面与手机应用，界面支持 14 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 为频道成员，带角色、所有者、预算与审批机制
- MCP 连接器接入 Linear/Sentry/Notion/Stripe 等，按 scope 授权
- agent 拥有独立 computer 与可实时观看、人工接管的浏览器
- 支持从 Grok Bot、ChatGPT dots、OpenBot.run 等应用导入 agent 数据

## 适用场景

- 团队在频道里直接给 agent 派活并审核其敏感操作
- 用 routines 让 agent 定时或按 GitHub/Sentry 事件自动工作
- 自托管一套人机共用的团队沟通与任务看板工作区

## 场景标签

`聊天机器人` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The open-source, self-hosted Slack alternative where your team and AI agents work together.
> L20: Agents join your channels and DMs with a role, an owner and a budget, work where everyone can see,

## 星数曲线

```mermaid
xychart-beta
    title "agentes-chat/agentes-chat 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1893 --> 2489
    line [1942, 1992, 2046, 2069, 2083, 2096, 2113, 2133, 2161, 2183, 2199, 2211, 2228, 2241, 2279, 2292, 2303, 2310, 2316, 2331, 2340, 2363, 2393, 2410, 2419, 2428, 2440]
```

2026-11-24 1,942 → 2026-12-23 2,440（+498）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `606c1dd8db8b` · [字段定义](../../DATASET.md)*
