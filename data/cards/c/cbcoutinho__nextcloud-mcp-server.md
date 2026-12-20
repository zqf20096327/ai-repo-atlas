# cbcoutinho/nextcloud-mcp-server

⭐ 443 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/cbcoutinho/nextcloud-mcp-server) · 个人维护

**把 AI 助手接入 Nextcloud 实例的 MCP 服务器**

独立的 Model Context Protocol 服务器，通过 REST/WebDAV API 对 10+ 个 Nextcloud 应用（Notes、Calendar、Contacts、Files、Deck、Mail 等）提供 110+ 个 CRUD 工具，供 Claude Desktop、Claude Code、IDE 等外部 MCP 客户端调用。支持 stdio 与 streamable-http 两种传输、三种鉴权模式（应用密码 Basic Auth、多用户 Login Flow v2），可按名禁用工具、按标签排除敏感文件。可选实验性语义搜索基于 Qdrant 向量库与嵌入服务；提供 Docker、Helm、uvx 等部署方式，另有托管服务 Astrolabe Cloud（开发中）。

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

- 110+ MCP 工具覆盖 10+ 个 Nextcloud 应用
- 支持 stdio 与 streamable-http 传输及 OAuth（Login Flow v2）多用户鉴权
- 实验性 RAG 语义搜索（Qdrant + 嵌入服务）与 PDF/DOCX OCR 处理
- 可禁用单个工具、按系统标签排除敏感文件

## 适用场景

- 用 Claude 等助手以自然语言管理我的 Nextcloud 笔记、日历、联系人
- 在 IDE 里通过 MCP 直接读写我 Nextcloud 网盘中的文件
- 为自己的 Nextcloud 文档搭建语义搜索问答
- 多用户环境下让团队成员各自安全访问自己的数据

## 场景标签

`知识库管理` `RAG` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L7: **A production-ready MCP server that connects AI assistants to your Nextcloud instance.**
> L11: This is a **dedicated standalone MCP server** designed for external MCP clients like Claude Code and IDEs. It runs 
> L62: - **110+ MCP Tools** - Comprehensive API coverage across 10 Nextcloud apps

## 星数曲线

```mermaid
xychart-beta
    title "cbcoutinho/nextcloud-mcp-server 星数(近 20 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 417 --> 445
    line [419, 420, 421, 422, 423, 426, 428, 431, 432, 431, 432, 433, 434, 435, 437, 439, 440, 442, 443, 443]
```

2026-11-21 419 → 2026-12-20 443（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8f8f99688c9a` · [字段定义](../../DATASET.md)*
