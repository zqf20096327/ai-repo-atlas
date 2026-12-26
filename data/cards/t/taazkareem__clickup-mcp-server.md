# taazkareem/clickup-mcp-server

⭐ 58 · Dockerfile · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/taazkareem/clickup-mcp-server) · 个人维护

**将 ClickUp 项目管理接入 AI 代理的 MCP 服务器**

基于 Model Context Protocol 的 ClickUp 集成服务器，通过自然语言管理任务、清单、迭代、评论、标签、文档、聊天和工时。提供 OAuth 2.1 混合认证（兼容 API Key/Team ID）、全局模糊搜索与名称自动解析、多账户工作区切换。功能覆盖任务 CRUD 与依赖、时间跟踪、文档与评论管理、目标/OKR、视图与任务模板、工作区级空间/文件夹/列表与 ACL 控制。需许可证密钥，提供月付/年付/买断三种许可。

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

- MCP 服务器通过自然语言操作 ClickUp 的任务、文档、评论、工时与工作区
- MCP OAuth 2.1 混合认证，支持多账户工作区单会话管理
- 分层模糊搜索与自动名称解析，无需输入 ID
- 通过远程 HTTPS 端点接入多种云端 AI 代理

## 适用场景

- 在对话中让 AI 代理查询和更新 ClickUp 任务与迭代
- 让常驻代理在晨报中纳入高优先级任务并在阻塞解除时提醒
- 通过 AI 管理工时记录、评论与文档

## 场景标签

`工作流自动化` `AI 助手` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L12: **Properly Connect ClickUp to AI Agents and Agentic Workflows**
> L14: _A high-performance Model Context Protocol (MCP) server for managing tasks, checklists, sprints, comments, tags, sp
> L63: This project transitioned from open-source to a paid model for sustainable full-time development and priority suppo

## 星数曲线

```mermaid
xychart-beta
    title "taazkareem/clickup-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-26"]
    y-axis "stars" 54 --> 59
    line [55, 56, 57, 58, 58]
```

2026-11-27 55 → 2026-12-26 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `26f90e81870b` · [字段定义](../../DATASET.md)*
