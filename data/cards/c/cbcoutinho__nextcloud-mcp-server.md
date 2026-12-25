# cbcoutinho/nextcloud-mcp-server

⭐ 450 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/cbcoutinho/nextcloud-mcp-server) · 个人维护

**让 AI 助手通过 MCP 操作 Nextcloud 数据的服务器**

独立的 MCP 服务器，连接外部 MCP 客户端（如 Claude Code、IDE）与用户的 Nextcloud 实例，提供覆盖 10+ 个 Nextcloud 应用（Notes、Calendar、Contacts、Files、Deck、Mail 等）的 110+ 个工具，支持 CRUD 操作。支持 stdio 与 streamable-http 两种传输方式，提供基于 app password 的三种认证模式（含多用户 Login Flow v2）。可选启用实验性语义搜索（RAG 管线，需 Qdrant 与嵌入服务）、文档 OCR 与文本提取。提供 Docker、Helm/Kubernetes、uvx 等部署方式，AGPL-3.0 许可。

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

- 110+ MCP 工具覆盖 10+ 个 Nextcloud 应用的 CRUD 操作
- 实验性语义搜索管线（需 Qdrant + Ollama，默认关闭）
- PDF/DOCX/图像的 OCR 与文本提取，带进度通知
- 多用户 Login Flow v2 认证与按标签排除敏感文件

## 适用场景

- 用自然语言让 AI 助手创建笔记、管理日程与联系人
- 在 IDE 或 Claude Code 中检索和操作自己 Nextcloud 里的文件
- 为自己的文档搭建带出处的语义搜索问答

## 场景标签

`知识库管理` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L7: **A production-ready MCP server that connects AI assistants to your Nextcloud instance.**
> L11: This is a **dedicated standalone MCP server** designed for external MCP clients like Claude Code and IDEs. It runs 
> L62: - **110+ MCP Tools** - Comprehensive API coverage across 10 Nextcloud apps

## 星数曲线

```mermaid
xychart-beta
    title "cbcoutinho/nextcloud-mcp-server 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 419 --> 452
    line [421, 422, 423, 426, 428, 431, 432, 431, 432, 433, 434, 435, 437, 439, 440, 442, 443, 444, 447, 450, 450]
```

2026-11-26 421 → 2026-12-25 450（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `22204ec5a68b` · [字段定义](../../DATASET.md)*
