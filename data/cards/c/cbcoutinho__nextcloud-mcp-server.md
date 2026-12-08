# cbcoutinho/nextcloud-mcp-server

⭐ 432 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/cbcoutinho/nextcloud-mcp-server) · 个人维护

**把 AI 助手接入 Nextcloud 实例的 MCP 服务器**

独立的 Model Context Protocol 服务器，运行在 Nextcloud 之外（Docker、Kubernetes、VM 或本地），供 Claude Code、IDE 等外部 MCP 客户端调用，通过自然语言对 Nextcloud 数据执行增删改查。提供 110+ 个工具覆盖 Notes、Calendar、Contacts、Files、Deck 等 10+ 应用，支持 Basic Auth 应用密码与 Login Flow v2 多用户认证，可选启用基于 Qdrant 与 Ollama 的语义搜索实验性 RAG 管线及 PDF/DOCX/图像的 OCR 文本提取。需自备 Nextcloud 实例与应用密码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 110+ MCP 工具覆盖 10+ 个 Nextcloud 应用的 CRUD 操作
- 可选语义搜索（实验性）：需 Qdrant 向量库与 Ollama 嵌入服务
- PDF/DOCX/图像 OCR 与文本提取，带进度通知
- 支持 streamable-http 与 stdio 两种传输方式及按工具名禁用、标签排除敏感文件

## 适用场景

- 用 Claude 等 AI 助手通过对话管理我的 Nextcloud 笔记、日历与联系人
- 让 AI 助手在我的 Nextcloud 文件上做 OCR 与语义检索
- 团队多用户场景下通过 OAuth/Login Flow v2 接入 AI 客户端

## 场景标签

`RAG` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L7: **A production-ready MCP server that connects AI assistants to your Nextcloud instance.**
> L11: This is a **dedicated standalone MCP server** designed for external MCP clients like Claude Code and IDEs. It runs 

## 星数曲线

```mermaid
xychart-beta
    title "cbcoutinho/nextcloud-mcp-server 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 405 --> 434
    line [407, 411, 413, 415, 416, 418, 419, 420, 421, 422, 423, 426, 428, 431, 432, 431, 431]
```

2026-11-08 407 → 2026-12-08 431（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cbac4447aa2f` · [字段定义](../../DATASET.md)*
