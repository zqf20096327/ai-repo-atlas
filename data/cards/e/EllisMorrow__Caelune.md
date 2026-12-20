# EllisMorrow/Caelune

⭐ 45 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/EllisMorrow/Caelune) · [官网](https://ellismorrow.github.io/Caelune/) · 个人维护 · 中文 README

**Windows 本地知识检索工具：索引私有文档并经 MCP 供 AI 客户端查询**

本地优先的 Windows 桌面应用，对用户本机的 Markdown、PDF 及 Tika 支持的文档建立可搜索索引，混合 SQLite FTS5 词法召回、结构信号、LanceDB 语义向量检索与可选 BGE 重排，结果带来源标签供直接审阅。可选的只读 MCP 服务器把同一检索核心暴露给 MCP 客户端，可查询状态与检索结果但不能建索引或修改数据。数据、模型与运行时组件均保存在本地数据根目录，更新检查默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：FTS5 词法召回 + LanceDB 向量搜索 + BAAI/bge-m3 与可选 bge-reranker-v2-m3
- 只读 MCP 服务器（status/search/read 三个工具）供 Claude Desktop、Cursor 等客户端接入
- 事件驱动 live watch，增量更新在一次性 worker 进程中执行
- PDF 与 Tika 扩展索引，Tika 目录覆盖 1,290 种格式条目

## 适用场景

- 为 Obsidian/Logseq 等 Markdown 笔记建立本地可搜索索引
- 让 MCP 兼容的 AI 客户端基于私有文档检索证据
- 审阅带来源标签的检索结果并复制上下文片段

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **A local-first Windows desktop app and read-only MCP server for searching private Markdown, PDF, and Tika-backed kn
> L24: The desktop app manages data roots, Runtime components, models, knowledge-base builds, live watch, queries, and res
> L83: - **Hybrid retrieval** — combines SQLite FTS5, structure-aware scoring, LanceDB vector search, `BAAI/bge-m3`, and o

## 星数曲线

```mermaid
xychart-beta
    title "EllisMorrow/Caelune 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-18", "2026-12-20"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-21 44 → 2026-12-20 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7cc641c0d1aa` · [字段定义](../../DATASET.md)*
