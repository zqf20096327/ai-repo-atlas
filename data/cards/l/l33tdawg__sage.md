# l33tdawg/sage

⭐ 273 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**为 AI agent 提供可审计、可治理的持久记忆与消息层**

SAGE 是面向 AI agent 的治理型记忆与消息层：每条记忆由 agent 签名写入，经验证生命周期（proposed→admitted）准入后进入召回，访问由注册、域权限与分级控制，并保留可检查的审计链。本地默认运行单验证者节点（CometBFT），多验证者部署需 BFT 法定人数；存储用 BadgerDB 记共识状态、SQLite/PostgreSQL+pgvector 投影记忆与向量。通过 MCP、Python SDK 或签名 REST API 接入，CEREBRUM 仪表盘提供本地管理与检查界面。个人安装不构成拜占庭冗余，准入检查不保证记忆内容为真。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 签名写入 + 共识准入的记忆生命周期与审计链
- MCP、Python SDK、签名 REST API 三种接入方式
- CEREBRUM 本地仪表盘：记忆探索、联邦状态与权限管理
- 任务收件箱与同身份会话接管等 agent 协作机制

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端跨会话保留并召回工作记忆
- 团队需要审计 agent 记录了哪些经验、由谁写入
- 多 agent 间分配任务并通过收件箱协调回复

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L167: |MCP|Giving an existing AI client memory and coordination tools|Connection guide · MCP reference|

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 266 --> 274
    line [267, 268, 269, 270, 271, 272, 273, 273]
```

2026-12-03 267 → 2027-01-01 273（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5caaca3e8561` · [字段定义](../../DATASET.md)*
