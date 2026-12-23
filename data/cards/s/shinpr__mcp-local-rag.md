# shinpr/mcp-local-rag

⭐ 446 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/shinpr/mcp-local-rag) · 个人维护 · 中文 README

**给开发者的本地优先 RAG 服务器：MCP/CLI 检索私有文档**

面向开发者的本地 RAG 服务器，索引本机 PDF、DOCX、Markdown、TXT 文件，检索结合语义相似度与关键词匹配，命中 API 名、类名、错误码等精确术语，结果附来源片段及标题/行号/页码供核对。通过 MCP 客户端或 npx CLI 使用，提供 9 个 MCP 工具与 sync/ingest/query/read-neighbors 等命令，支持自定义嵌入模型、混合权重、外部重排。需 Node.js 22.20+；首次联网下载约 90MB 模型后可离线运行，文档不发送到嵌入 API。不支持 Excel/PPT/图片/源码文件扩展名。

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

- 本地嵌入模型索引，文档不发送到嵌入 API，下载模型后可离线运行
- 语义相似度+关键词加权混合检索，支持 --scope 路径前缀过滤
- 9 个 MCP 工具与 CLI 双入口，query 输出 JSON 可管道给其他工具
- 支持自定义 Hugging Face 嵌入模型、外部重排命令与 Agent Skills 安装

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端检索本地技术文档并引用原文
- 在终端用 CLI 索引和查询项目文档，输出接入其他工具
- 离线或隐私敏感环境下对 PDF/Markdown 做语义搜索

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L21: Search private documents from an MCP client or the terminal without sending them to an
> L24: mcp-local-rag indexes PDF, DOCX, Markdown, and text files on your machine. Search combines
> L160: |`query_documents`|Search with semantic matching and keyword boost|

## 星数曲线

```mermaid
xychart-beta
    title "shinpr/mcp-local-rag 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 435 --> 447
    line [436, 437, 439, 440, 439, 440, 442, 443, 444, 445, 446, 446]
```

2026-11-24 436 → 2026-12-23 446（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e60e5b7298c7` · [字段定义](../../DATASET.md)*
