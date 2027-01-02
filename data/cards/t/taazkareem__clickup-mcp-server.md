# taazkareem/clickup-mcp-server

⭐ 58 · Dockerfile · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/taazkareem/clickup-mcp-server) · 个人维护

**将 ClickUp 项目管理接入 AI agent 的 MCP 服务器**

基于 Model Context Protocol 的 ClickUp 集成服务器：以自然语言管理任务、清单、冲刺、评论、标签、文档、聊天、时间跟踪、目标 OKR 与工作区空间/文件夹/列表，提供模糊搜索与自动名称解析、多账户支持，认证兼容 OAuth 2.1 与 API Key。已从开源转为付费许可模式，通过远程 HTTPS 端点或 npx stdio 运行，README 覆盖 Grok Bot、Meta Muse、ChatGPT Dots、Claude Duet 等多个 MCP 宿主的配置步骤。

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

- 任务/文档/聊天/时间/目标等全量 CRUD 工具集
- MCP OAuth 2.1 与 API Key 混合认证，多账户单会话管理
- 全局分层模糊搜索与自动名称解析（无需 ID）
- 远程 Streamable HTTP 端点与 npx stdio 两种接入方式

## 适用场景

- 让 AI agent 用自然语言增删改查 ClickUp 任务与子任务
- 在 ChatGPT/Claude 等客户端里接入自己的 ClickUp 工作区
- 用 AI 跟踪冲刺进度、依赖阻塞与每日简报

## 场景标签

 · 领域:AI 生态/工具集成

## 证据(README 行号)

> L12: **Properly Connect ClickUp to AI Agents and Agentic Workflows**
> L14: _A high-performance Model Context Protocol (MCP) server for managing tasks, checklists, sprints, comments, tags, sp

## 星数曲线

```mermaid
xychart-beta
    title "taazkareem/clickup-mcp-server 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-14", "2026-12-19", "2027-01-02"]
    y-axis "stars" 54 --> 59
    line [55, 56, 57, 58, 58]
```

2026-12-04 55 → 2027-01-02 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fadbc01ed788` · [字段定义](../../DATASET.md)*
