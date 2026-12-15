# taazkareem/clickup-mcp-server

⭐ 57 · Dockerfile · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/taazkareem/clickup-mcp-server) · 个人维护

**让 AI Agent 通过 MCP 协议管理 ClickUp 任务的 Server**

基于 Model Context Protocol 的 ClickUp 集成服务器，将任务、清单、冲刺、评论、标签、文档、聊天、时间跟踪等 ClickUp 功能以自然语言方式开放给 AI 客户端。支持多账户工作区、OAuth 2.1 与 API Key 混合认证、全局模糊搜索与自动名称解析。项目已从开源转为付费模式，需购买许可证（月付 $9 / 年付 $59 / 买断 $119），通过远程 HTTPS MCP 端点或 npx stdio 方式连接各主流 MCP 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供远程 MCP 端点与 npx stdio 两种接入方式
- OAuth 2.1 与 API Key/Team ID 混合认证，多账户支持
- 覆盖任务 CRUD、冲刺检测、文档、评论聊天、时间跟踪、OKR 等工具面
- 全局模糊搜索并自动解析名称，无需手动传 ID

## 适用场景

- 在 Claude/Cursor/ChatGPT 等 MCP 客户端中用对话管理 ClickUp 任务
- 让常驻 AI Agent 监控冲刺任务并纳入每日简报
- 跨多个 ClickUp 工作区在一个会话中切换操作

## 场景标签

 · 领域:AI 生态/工具集成

## 证据(README 行号)

> L12: **Properly Connect ClickUp to AI Agents and Agentic Workflows**
> L14: _A high-performance Model Context Protocol (MCP) server for managing tasks, checklists, sprints, comments, tags, sp
> L63: This project transitioned from open-source to a paid model for sustainable full-time development and priority suppo

## 星数曲线

```mermaid
xychart-beta
    title "taazkareem/clickup-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-11-26", "2026-12-10", "2026-12-14", "2026-12-15"]
    y-axis "stars" 52 --> 58
    line [53, 54, 55, 56, 57, 57]
```

2026-11-16 53 → 2026-12-15 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a6087c54294b` · [字段定义](../../DATASET.md)*
