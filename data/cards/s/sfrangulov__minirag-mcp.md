# sfrangulov/minirag-mcp

⭐ 59 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/sfrangulov/minirag-mcp) · 个人维护

**给 MCP 客户端提供本地文档混合检索的 RAG 服务器**

以 Python 实现的本地优先 RAG MCP 服务器：指向一个文档文件夹，为 Claude Code、Cursor、Codex 等 MCP 客户端提供语义向量相似度与 BM25 关键词加权融合的混合检索。通过 markitdown 摄入 12 种文件格式，支持可选 Tesseract OCR、本地文档标注、文件名检索；嵌入、重排与标注模型可由 llama.cpp 服务器承载，除首次模型下载与显式 URL 抓取外无网络调用。除 MCP 工具外提供 CLI，同一索引可被多个客户端共享；安装依赖约 650MB，首次同步下载约 2.24GB 嵌入模型。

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

- 语义向量 + BM25 关键词排序的加权 RRF 混合检索
- markitdown 摄入 12 种格式，可选 [ocr]/[classify] 扩展
- 多索引单服务器：一个进程经本地 HTTP + token 托管多个索引
- 除模型下载与显式 ingest_url 外全部本地运行

## 适用场景

- 在 Claude Code / Cursor 中对本地文档库做检索问答
- 把 PDF/DOCX 等文档一次性索引后按节检索，避免每次会话重复读全文
- 英文、俄文等多语言文档集的本地检索
- 需要'列出全部提及'类完整计数答案的文档检索

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: A local-first RAG (retrieval-augmented generation) MCP server. Point it at a
> L14: folder of documents and it gives your MCP client (Claude Code, Cursor, Codex,
> L26: built on fastmcp,

## 星数曲线

```mermaid
xychart-beta
    title "sfrangulov/minirag-mcp 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-29"]
    y-axis "stars" 57 --> 61
    line [58, 59, 58, 60, 59, 59]
```

2026-10-27 58 → 2026-11-29 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9b7565b8bc99` · [字段定义](../../DATASET.md)*
