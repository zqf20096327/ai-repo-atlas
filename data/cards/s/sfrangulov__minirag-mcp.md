# sfrangulov/minirag-mcp

⭐ 58 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sfrangulov/minirag-mcp) · 个人维护

**本地运行的 RAG MCP 服务器：为文档文件夹提供混合检索**

面向 MCP 客户端的本地优先 RAG 服务器：对指定文档文件夹提供语义向量检索与 BM25 关键词加权融合的混合搜索（加权 Reciprocal Rank Fusion），支持 12 种文件格式经 markitdown 摄取、多语言嵌入模型、LanceDB 索引、可选 OCR 与文档分类。除首次模型下载与显式 URL 抓取外，摄取、索引、查询均不联网，嵌入/重排/标注可由本机 llama.cpp server 承担。以 Python 包与 CLI 形式提供，当前 PyPI 默认安装 1.1.1，v2 为预发布版本。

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

- 语义向量与 BM25 关键词检索经加权 RRF 融合的混合搜索
- 12 种文件格式经 markitdown 摄取，含可选 Tesseract OCR
- 默认嵌入模型 intfloat/multilingual-e5-large 覆盖约 100 种语言
- 同一服务器经 indexes.toml 通过本地 HTTP 令牌托管多个索引

## 适用场景

- 让 Claude Code 或 Cursor 直接检索我的本地文档库
- 把 PDF/DOCX 等文档一次性转换索引后在对话中按需引用
- 在离线环境对本地语料做语义加关键词的混合检索

## 场景标签

`RAG` `语义搜索` `编码 Agent` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L13: A local-first RAG (retrieval-augmented generation) MCP server. Point it at a
> L24: It is a Python, MCP-native analog of
> L26: built on fastmcp,

## 星数曲线

```mermaid
xychart-beta
    title "sfrangulov/minirag-mcp 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 56 --> 60
    line [59, 58, 57, 58, 58]
```

2026-12-02 59 → 2027-01-01 58（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b86a5b7b5d4d` · [字段定义](../../DATASET.md)*
