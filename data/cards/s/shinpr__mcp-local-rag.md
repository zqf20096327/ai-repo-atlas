# shinpr/mcp-local-rag

⭐ 454 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shinpr/mcp-local-rag) · 个人维护

**开发者本地私有文档 RAG 搜索服务器，经 MCP 或 CLI 使用**

面向开发者的本地优先 RAG 服务器：索引本机 PDF、DOCX、Markdown 与文本文件，检索时将语义相似度与关键词匹配结合，以命中 API 名、类名、错误码等技术词。结果附带来源片段及标题、行号、页码供核对引用。通过 MCP 集成到 Claude Code、Codex、OpenCode、Cursor 等客户端，也提供独立 CLI；查询输出 JSON 可管道到其他工具。需 Node.js 22.20+，无 API key、Docker 或外部数据库，首次下载约 90MB 嵌入模型后可离线运行；不支持 Excel、PowerPoint、图片与源码扩展名的文件摄取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义+关键词混合检索，可调 RAG_HYBRID_WEIGHT 权重
- 9 个 MCP 工具与 CLI 双入口，查询输出 JSON 可管道
- 支持外部重排序命令 RAG_RERANK_CMD 与可替换 HF 嵌入模型
- 文件操作限定在配置的文档根目录内作为安全边界

## 适用场景

- 不把私有文档发到外部嵌入 API 的前提下做本地检索
- 在 IDE 的 AI 客户端中直接查询本地代码与技术文档
- 为本地文档语料建索引并按路径前缀缩小搜索范围

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L24: mcp-local-rag indexes PDF, DOCX, Markdown, and text files on your machine. Search combines
> L44: Use one of the examples below, or register `npx -y mcp-local-rag` and set `BASE_DIR` using your

## 星数曲线

```mermaid
xychart-beta
    title "shinpr/mcp-local-rag 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 438 --> 455
    line [439, 440, 439, 440, 442, 443, 444, 445, 446, 448, 449, 450, 451, 452, 454, 454]
```

2026-12-02 439 → 2027-01-01 454（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8f63a39be728` · [字段定义](../../DATASET.md)*
