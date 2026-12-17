# cbcoutinho/nextcloud-mcp-server

⭐ 442 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/cbcoutinho/nextcloud-mcp-server) · 个人维护

**把 AI 助手接入 Nextcloud 数据的独立 MCP 服务器**

独立运行的 Model Context Protocol 服务器，供 Claude Code、IDE 等外部 MCP 客户端调用，跨 10 余个 Nextcloud 应用提供 110+ 工具：笔记、日历、联系人、文件（WebDAV）、Deck、Cookbook、Mail、Talk 等的 CRUD 操作。支持 PDF/DOCX/图片的 OCR 与文本抽取，实验性语义检索（RAG 管线，需 Qdrant 与嵌入服务）。认证采用应用专用密码，多用户经 Login Flow v2 走 OAuth。通过 Docker/Kubernetes(Helm)/本地方式部署，工具可按名称禁用，敏感文件可按标签排除。AGPL-3.0 许可。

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
- 实验性语义检索管线（Qdrant 向量库 + 嵌入服务）
- PDF/DOCX/图片 OCR 与文本抽取
- 多用户认证：Login Flow v2 + OAuth，按用户身份隔离访问

## 适用场景

- 用 Claude 等对话助手直接创建笔记、管理日程和联系人
- 让 MCP 客户端按语义检索 Nextcloud 中的文件与笔记
- 团队多用户部署并按用户身份控制数据访问权限

## 场景标签

`RAG` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L7: **A production-ready MCP server that connects AI assistants to your Nextcloud instance.**
> L11: This is a **dedicated standalone MCP server** designed for external MCP clients like Claude Code and IDEs. It runs 
> L62: - **110+ MCP Tools** - Comprehensive API coverage across 10 Nextcloud apps

## 星数曲线

```mermaid
xychart-beta
    title "cbcoutinho/nextcloud-mcp-server 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 414 --> 442
    line [416, 418, 419, 420, 421, 422, 423, 426, 428, 431, 432, 431, 432, 433, 434, 435, 437, 439, 440]
```

2026-11-18 416 → 2026-12-17 440（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d410694f1724` · [字段定义](../../DATASET.md)*
