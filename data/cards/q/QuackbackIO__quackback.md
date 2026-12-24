# QuackbackIO/quackback

⭐ 423 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/QuackbackIO/quackback) · [官网](https://quackback.io) · 组织维护

**开源客服与反馈平台，含工单、帮助中心与AI回复**

开源客户支持与反馈平台：共享收件箱（实时聊天、邮件、工单）、帮助中心、状态页、反馈看板、路线图与更新日志共用同一客户数据。Quackback AI 从帮助中心回答客户、无法处理时转人工，并为团队起草回复；内置 MCP 服务器供外部 AI 工具操作反馈与工单。AGPL-3.0 许可，可使用云托管或经 Docker Compose 自托管，仅需 PostgreSQL，最低 1 CPU 核与 1 GB 内存。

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

- 共享收件箱：实时聊天、邮件与工单，含分配、宏、SLA 与工作流
- AI 从帮助中心回答客户并转人工，Copilot 为团队起草回复
- 内置 MCP 服务器，外部 AI 客户端可搜索、分诊反馈与工单
- 自托管含全部功能（SSO、审计日志），无需许可密钥

## 适用场景

- 集中管理客户聊天、邮件与工单并让 AI 先行回复
- 收集功能请求投票并在发布时自动通知投票客户
- 自托管部署客服系统且数据留在自有数据库
- 通过 MCP 让 Claude/Cursor 等 AI 工具操作工单与反馈

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Open-source customer support and feedback.
> L35: - **AI built in.** Quackback AI answers customers and drafts replies for your team, and an MCP server lets your own
> L62: - **MCP server**, so AI tools can work in Quackback.

## 星数曲线

```mermaid
xychart-beta
    title "QuackbackIO/quackback 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 370 --> 427
    line [374, 375, 376, 377, 379, 380, 385, 388, 391, 399, 400, 404, 405, 407, 412, 413, 416, 417, 418, 419, 420, 421, 423]
```

2026-11-29 374 → 2026-12-24 423（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5c181df29c97` · [字段定义](../../DATASET.md)*
