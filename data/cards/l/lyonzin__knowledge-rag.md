# lyonzin/knowledge-rag

⭐ 320 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lyonzin/knowledge-rag) · [官网](https://pypi.org/project/knowledge-rag/) · 个人维护

**面向 Claude Code/Cursor 等 MCP 客户端的本地 RAG 检索服务器**

以 MCP 服务器形式运行，将本机文档与代码索引后向 Claude Code、Cursor、VS Code 等 MCP 客户端提供 13 个检索工具：BM25 关键词与向量相似度混合检索、交叉编码器重排、MMR 多样化。单一 Python 进程内嵌 ChromaDB 与 SQLite FTS5，无 Docker、数据库服务器与 API key，模型缓存后可离线工作；文件变更 10 秒后自动重建索引。默认支持 33 种文件类型（23 种为代码/基础设施文件），不生成回答、无 UI、不做 OCR，回答由客户端的 LLM 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 MCP 工具，混合检索（BM25+向量）与交叉编码器重排默认开启
- 单进程内嵌 ChromaDB 与 FTS5：无需 Docker、数据库服务器与 API key
- 35 种解析器、默认 33 种文件类型，保留函数/类/导入名元数据
- watcher 监听文件变更自动重建索引，支持停机不停检索的整库替换

## 适用场景

- 让 Claude Code 直接检索我本地的文档和代码库
- 在无外网/API key 的环境下做本地知识检索
- 给代码仓库建索引并随文件改动保持更新

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: **knowledge-rag** is a local retrieval-augmented generation (RAG) server for the Model Context Protocol (MCP). It in
> L93: |**knowledge-rag**|✅ 13 tools|❌ (serves clients)|✅ (+FTS5)|✅|✅|✅|
> L131: **Where knowledge-rag differs.** It is the only row with hybrid search and cross-encoder reranking both on by defa

## 星数曲线

```mermaid
xychart-beta
    title "lyonzin/knowledge-rag 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-26", "2026-12-28"]
    y-axis "stars" 305 --> 321
    line [306, 308, 310, 313, 314, 315, 316, 317, 318, 317, 318, 319, 320, 320]
```

2026-11-29 306 → 2026-12-28 320（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `334e02d9db8f` · [字段定义](../../DATASET.md)*
