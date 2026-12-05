# taazkareem/clickup-mcp-server

⭐ 55 · Dockerfile · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/taazkareem/clickup-mcp-server) · 个人维护

**把 ClickUp 项目管理接入 AI agent 的 MCP 服务器**

一个 Model Context Protocol (MCP) 服务器，将 ClickUp 工作空间暴露给 AI agent：提供任务 CRUD、清单、sprint、评论、标签、空间/列表/文件夹、文档、聊天频道、时间跟踪、目标与 OKR、视图和任务模板等工具，支持自然语言日期与全局模糊搜索自动解析实体。支持多账户工作空间与 OAuth 2.1/API Key 混合认证，提供远程 HTTPS 端点与本地 stdio 两种接入方式。该项目已从开源转向付费授权模式，需购买许可证密钥后使用。README 按宿主（Grok Bot、Meta Muse、ChatGPT Dots、Claude Duet 等）分别给出配置步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖任务、文档、聊天、时间跟踪、目标 OKR、视图与模板的 MCP 工具集
- 多账户支持：单会话内管理多个已授权工作空间
- OAuth 2.1 与 API Key/Team ID 混合认证，会话隔离缓存
- 提供远程 Streamable HTTP 端点与 npx 本地 stdio 两种运行方式

## 适用场景

- 让 AI agent 通过对话创建、更新、检索 ClickUp 任务
- 在每日晨报或工作流中整合 ClickUp 任务状态
- 在 ChatGPT/Claude 等 agent 中配置自定义 MCP 连接器管理项目

## 场景标签

 · 领域:项目管理/LLM 基础设施

## 证据(README 行号)

> L12: **Properly Connect ClickUp to AI Agents and Agentic Workflows**
> L14: _A high-performance Model Context Protocol (MCP) server for managing tasks, checklists, sprints, comments, tags, sp
> L63: This project transitioned from open-source to a paid model for sustainable full-time development and priority suppo

## 星数曲线

```mermaid
xychart-beta
    title "taazkareem/clickup-mcp-server 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-20", "2026-11-26", "2026-12-05"]
    y-axis "stars" 52 --> 56
    line [53, 54, 55, 55]
```

2026-11-02 53 → 2026-12-05 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `5673bd504438` · [字段定义](../../DATASET.md)*
