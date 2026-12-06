# QuackbackIO/quackback

⭐ 385 · TypeScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/QuackbackIO/quackback) · [官网](https://quackback.io) · 组织维护

**开源自托管客服与用户反馈平台，含 AI 回答与草稿**

整合客服工箱（实时聊天/邮件/工单）、帮助中心、状态页、反馈看板、路线图与更新日志的一体化平台。Quackback AI 基于帮助中心回答客户问题并在需要时转人工，Copilot 为团队起草回复；内置 MCP 服务器供外部 AI 工具接入。提供 Cloud 托管（14 天试用）与 Docker Compose 自托管两种方式，AGPL-3.0 许可，自托管含全部功能且无许可密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 从帮助中心回答客户并转人工，Copilot 起草回复
- 内置 MCP 服务器（/api/mcp），支持 Claude、Cursor 等客户端接入
- 25 个集成，含 Linear/Jira/Slack/HubSpot/Zapier
- 自托管仅需 PostgreSQL，最低 1 CPU 核与 1 GB 内存

## 适用场景

- 自托管一套客服工单与实时聊天系统
- 收集用户功能建议投票并同步发布路线图与更新日志
- 让内部 AI agent 通过 MCP 检索和处理工单与反馈

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Open-source customer support and feedback.
> L35: - **AI built in.** Quackback AI answers customers and drafts replies for your team, and an MCP server lets your own
> L46: - **Quackback AI.** Answers customers from your help center and hands over to a person when it should. Copilot draf

## 星数曲线

```mermaid
xychart-beta
    title "QuackbackIO/quackback 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 373 --> 386
    line [374, 375, 376, 377, 379, 380, 385]
```

2026-11-29 374 → 2026-12-06 385（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `26d17b4e0abf` · [字段定义](../../DATASET.md)*
