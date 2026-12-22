# taazkareem/clickup-mcp-server

⭐ 58 · Dockerfile · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/taazkareem/clickup-mcp-server) · 个人维护

**将 ClickUp 项目管理接入 AI agent 的 MCP 服务器**

基于 Model Context Protocol 的服务器，让 AI agent 通过自然语言管理 ClickUp 工作区，覆盖任务、清单、冲刺、评论、标签、空间、列表、文件夹、文件、文档、聊天与时间追踪。提供多账户支持、OAuth 2.1 与 API Key 兼容认证、分层模糊搜索与自动名称解析。项目已从开源转为付费模式，需购买许可证；支持远程 HTTPS 端点与本地 stdio（npx）两种接入方式，README 逐一给出各 MCP 宿主（Grok Bot、Meta Muse、ChatGPT Dots、Claude Duet 等）的配置步骤。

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

- 任务/文档/聊天/目标/视图等全维度 CRUD 工具集
- MCP OAuth 2.1 认证，兼容 API Key/Team ID
- 支持多工作账户与对话中切换工作区
- 远程 Streamable HTTP 与本地 npx stdio 两种接入方式

## 适用场景

- 用自然语言在 AI 客户端中管理 ClickUp 任务与冲刺
- 让常驻 agent（如 Claude Duet）跟踪与更新项目状态
- 多工作区用户在单一会话中切换管理不同空间

## 场景标签

 · 领域:项目管理/LLM工具集成

## 证据(README 行号)

> L14: _A high-performance Model Context Protocol (MCP) server for managing tasks, checklists, sprints, comments, tags, sp
> L88: ### 2. Choose your MCP Host & Transport
> L96: **Remote MCP Endpoint:** `https://clickup-mcp.taazkareem.com/mcp` (Streamable HTTP)

## 星数曲线

```mermaid
xychart-beta
    title "taazkareem/clickup-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-22"]
    y-axis "stars" 53 --> 59
    line [54, 55, 56, 57, 58, 58]
```

2026-11-23 54 → 2026-12-22 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `98d8fa500027` · [字段定义](../../DATASET.md)*
