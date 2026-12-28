# taazkareem/clickup-mcp-server

⭐ 58 · Dockerfile · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/taazkareem/clickup-mcp-server) · 个人维护

**让 AI agent 通过 MCP 管理ClickUp 项目的服务器**

一个 Model Context Protocol 服务器，将 ClickUp 项目管理接入 AI agent 与 agentic 工作流，通过自然语言操作任务、清单、冲刺、评论、标签、文档、聊天与时间跟踪。支持 OAuth 2.1 与 API Key 两种认证，提供多工作区账号、全局模糊搜索与自动名称解析。提供远程 HTTPS MCP 端点及 npx 本地 stdio 运行方式，覆盖任务 CRUD、时间跟踪、文档、目标 OKR、视图与工作区层级管理。项目已从开源转为付费许可模式。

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

- 通过 MCP 协议以自然语言管理 ClickUp 任务、清单、冲刺、评论、文档等
- 支持 OAuth 2.1 与 API Key/Team ID 兼容认证及多账号工作区切换
- 提供远程 Streamable HTTP 端点与 npx 本地 stdio 两种接入方式
- 全局模糊搜索与任务/列表/文件夹名称自动解析，无需 ID

## 适用场景

- 让 Claude/Cursor/ChatGPT 等 agent 读写我的 ClickUp 任务与冲刺
- 在对话中用自然语言记录工时、管理文档和评论
- 为团队工作流配置定时主动提醒与晨间简报

## 场景标签

 · 领域:生产力/项目管理系统集成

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `2fc777a86a5a` · [字段定义](../../DATASET.md)*
