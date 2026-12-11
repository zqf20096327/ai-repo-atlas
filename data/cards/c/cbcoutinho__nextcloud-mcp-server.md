# cbcoutinho/nextcloud-mcp-server

⭐ 433 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/cbcoutinho/nextcloud-mcp-server) · 个人维护

**连接 AI 助手与 Nextcloud 的独立 MCP 服务器**

一个独立部署的 MCP 服务器，将 Claude Code、IDE 等外部 MCP 客户端接入 Nextcloud 实例，通过自然语言对 Nextcloud 应用数据执行 CRUD 操作。覆盖 Notes、Calendar、Contacts、Files、Deck 等 10+ 个应用的 110+ 工具，支持 Basic Auth 与 Login Flow v2 多用户认证，提供 Docker/Helm/uvx 等多种部署方式。可选启用基于 Qdrant 与 Ollama 的实验性语义搜索（RAG）管线，并支持按标签排除敏感文件、禁用单个工具等配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 110+ MCP 工具覆盖 10+ 个 Nextcloud 应用
- 语义搜索（实验性）：Notes/Files/News/Deck/Mail 的向量检索，需 Qdrant + Ollama
- 文档处理：PDF/DOCX/图像的 OCR 与文本提取
- Basic Auth 与 Login Flow v2（OAuth）多用户认证

## 适用场景

- 让 Claude 等 AI 助手读写我的 Nextcloud 笔记、日历和文件
- 在 IDE 中通过自然语言管理 Nextcloud 任务与看板
- 按语义检索 Nextcloud 中的文档与消息
- 为团队托管部署多用户的 Nextcloud AI 接入层

## 场景标签

`知识库管理` `RAG` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L7: **A production-ready MCP server that connects AI assistants to your Nextcloud instance.**
> L11: This is a **dedicated standalone MCP server** designed for external MCP clients like Claude Code and IDEs. It runs 
> L62: - **110+ MCP Tools** - Comprehensive API coverage across 10 Nextcloud apps

## 星数曲线

```mermaid
xychart-beta
    title "cbcoutinho/nextcloud-mcp-server 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 409 --> 435
    line [411, 413, 415, 416, 418, 419, 420, 421, 422, 423, 426, 428, 431, 432, 431, 432, 433, 433]
```

2026-11-12 411 → 2026-12-11 433（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8fe9d1489086` · [字段定义](../../DATASET.md)*
