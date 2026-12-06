# itsmostafa/qi

⭐ 43 · Go · MIT · 推送 2026-10-26 · [GitHub](https://github.com/itsmostafa/qi) · 个人维护

**本地搜索 CLI：把笔记/文档索引成可引用检索结果供人与 AI agent 使用**

将笔记与文档按标题、代码块、段落切分为 chunk，索引进单个本地 SQLite 文件（FTS5）；检索返回每文档一条最佳命中，附带标题路径、SHA-256 内容哈希、qi:// URI 与行号区间，agent 可用 `qi get --lines` 只取命中的那几行而非读取整个文件。支持 BM25 关键词、向量（需配置 OpenAI /v1/embeddings 兼容的 embedding 服务，如 Ollama/llama.cpp）与 RRF 混合检索，提供 JSON/text/markdown 输出、日期过滤、git pull 后自动重建索引的 hook。macOS/Linux 离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命中带哈希、URI 与行号区间，可被 agent 精确引用
- BM25+向量+RRF 混合检索，向量侧需 embedding 服务
- 支持 Claude Code plugin 与 agent skill
- 单 SQLite 文件索引，离线运行，增量重建索引

## 适用场景

- 让 Claude Code 等 agent 检索本地笔记并按行号引用原文
- 本地知识库的快速关键词与混合检索
- 在 git pull 后自动保持索引最新

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: qi indexes your notes and docs into one local SQLite file and answers searches with the exact file and line range of
> L23: qi does the retrieval up front. `qi index` splits each document into chunks at headings, code fences and paragraph 

## 星数曲线

```mermaid
xychart-beta
    title "itsmostafa/qi 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 42 --> 45
    line [44, 43, 43]
```

2026-11-06 44 → 2026-12-06 43（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9b792ccba267` · [字段定义](../../DATASET.md)*
