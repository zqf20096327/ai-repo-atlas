# taazkareem/clickup-mcp-server

⭐ 58 · Dockerfile · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/taazkareem/clickup-mcp-server) · 个人维护

**通过 MCP 协议将 ClickUp 接入 AI 客户端的项目管理服务器**

一个 Model Context Protocol 服务器，让 AI 客户端通过自然语言管理 ClickUp 的任务、清单、迭代、评论、标签、文档、聊天和时间跟踪，覆盖任务 CRUD、子任务、依赖、模板、目标 OKR、视图与工作区层级操作。支持远程 HTTPS 端点与本地 npx 运行两种方式，提供 OAuth 2.1 与 API Key 混合认证、多账号工作区切换、全局模糊搜索与自动名称解析。项目已从开源转为付费许可模式，需购买 license key 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程 MCP 端点（Streamable HTTP）与本地 npx 运行两种接入方式
- OAuth 2.1 与 API Key/Team ID 混合认证，支持多账号工作区单会话管理
- 任务、文档、评论/聊天、时间跟踪、目标 OKR、视图与工作区全量 CRUD 工具
- 分层模糊搜索与自动名称解析，无需手动提供 ID

## 适用场景

- 在 AI 客户端中用自然语言创建和管理 ClickUp 任务与迭代
- 让常驻 AI 代理监控任务动态并纳入每日简报
- 通过 AI 助手管理文档、评论与聊天频道

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: **Properly Connect ClickUp to AI Agents and Agentic Workflows**
> L14: _A high-performance Model Context Protocol (MCP) server for managing tasks, checklists, sprints, comments, tags, sp
> L63: This project transitioned from open-source to a paid model for sustainable full-time development and priority suppo

## 星数曲线

```mermaid
xychart-beta
    title "taazkareem/clickup-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-28"]
    y-axis "stars" 54 --> 59
    line [55, 56, 57, 58, 58]
```

2026-11-29 55 → 2026-12-28 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d647e9372757` · [字段定义](../../DATASET.md)*
