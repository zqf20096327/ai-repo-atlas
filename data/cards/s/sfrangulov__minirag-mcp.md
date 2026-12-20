# sfrangulov/minirag-mcp

⭐ 58 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/sfrangulov/minirag-mcp) · 个人维护

**本地运行的 RAG MCP 服务器：为文档目录提供混合检索**

Python 编写的 local-first RAG MCP 服务器，指向一个文档目录后，为 MCP 客户端提供语义向量相似与 BM25 关键词加权融合的混合检索（加权 RRF 融合，可选 cross-encoder 重排）。通过 markitdown 摄入 12 种文件格式，默认嵌入模型覆盖约 100 种语言，索引存于 LanceDB；除首次模型下载与显式 URL 抓取外不联网。提供 11 个 MCP 工具与同索引 CLI，支持一个服务器托管多个索引、llama.cpp 作为可选模型端点、OCR 与文档分类为可选 extra。安装约 650 MB 依赖，首次同步下载 2.24 GB 模型并占用约 3.3 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语义向量 + BM25 关键词加权 RRF 融合的混合检索
- markitdown 摄入 12 种格式，可选 Tesseract/Apple Vision OCR
- 一个服务器经本地 HTTP + token 托管多个索引，各项目按 URL 接入
- 默认嵌入模型 intfloat/multilingual-e5-large 覆盖约 100 种语言

## 适用场景

- 让 Claude Code/Cursor 等客户端直接检索我的本地文档库
- 离线环境下对 PDF/DOCX 等资料建立可查询索引
- 按项目隔离管理多个文档索引并通过 URL 连接
- 从终端用 CLI 检查和管理索引而不经 MCP 客户端

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: A local-first RAG (retrieval-augmented generation) MCP server. Point it at a
> L26: built on fastmcp,
> L87: - **MCP server and CLI over the same indexes** — inspect and manage an index

## 星数曲线

```mermaid
xychart-beta
    title "sfrangulov/minirag-mcp 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-16", "2026-12-20"]
    y-axis "stars" 57 --> 61
    line [60, 59, 58, 58]
```

2026-11-21 60 → 2026-12-20 58（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `28d005550014` · [字段定义](../../DATASET.md)*
