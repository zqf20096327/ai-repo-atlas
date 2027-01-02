# kalyanraospj/pdf4rag

⭐ 3 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kalyanraospj/pdf4rag) · [官网](https://kalyanraospj.github.io/pdf4rag/) · 个人维护

**给 RAG 开发者的确定性 PDF 解析/分块库**

基于 PDFium 的 Rust/Python PDF 解析工具，同一编译核心以 CLI、Rust crate 和 Python wheel 三种形态发布，输出 Markdown、JSON、HTML 表格与 RAG 分块。核心机制包括递归 XY-cut 多栏阅读顺序还原、4 类表格识别、字体层级标题恢复、8 种内置分块策略，以及行级 bbox 高亮与页面 PNG 生成。默认路径零 ML 依赖、确定性输出；低文本/扫描页可经 SHA-256 缓存路由到 OpenAI 兼容端点。提供 MCP Server 与 LangChain/LlamaIndex 等集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 Rust 核心提供 CLI、cargo crate 与预编译 Python wheel
- 8 种内置 RAG 分块策略与行级 highlights（page/bbox/bbox_norm）
- 支持 ruled/booktabs/zebra/borderless 四类表格，输出 HTML/JSON colspan/rowspan
- MCP Server 暴露 inspect_pdf/parse_pdf/chunk_pdf/extract_tables 四个工具

## 适用场景

- 把论文、报告等 PDF 转成 Markdown 供 LLM 检索
- 为 RAG 管道生成可溯源的分块并保留页码/坐标引用
- 批量提取 PDF 中的表格为 HTML/JSON
- 在 Claude Desktop/Cursor 等客户端中通过 MCP 解析 PDF

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L32: `pdf4rag` turns raw PDF coordinates into structured, retrieval-ready output — **without** pulling gigabytes of PyTo
> L37: - **Configurable RAG chunking & PDF source traceability:** 8 built-in strategies (`structure`, `fixed`, `recursive`
> L90: **LangChain, LangGraph, LlamaIndex, Haystack, CrewAI, PydanticAI, OpenAI Agents SDK, Google ADK & Vector DBs** (all

## 星数曲线

```mermaid
xychart-beta
    title "kalyanraospj/pdf4rag 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c6b279737806` · [字段定义](../../DATASET.md)*
