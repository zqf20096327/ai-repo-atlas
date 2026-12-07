# HelixDB/helix-db

⭐ 6,345 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/HelixDB/helix-db) · [官网](https://helix-db.com) · 组织维护

**面向 AI 应用的图数据库：内置向量与全文检索**

用 Rust 编写的开源（Apache 2.0）图数据库，构建在对象存储之上，将实体、关系、嵌入向量与文本存于同一事务引擎，支持图遍历、近似最近邻向量检索（可被图遍历预过滤）与 BM25 关键词检索的组合查询。提供 Rust/TypeScript/Python/Go 四种 SDK，通过 HTTP 端点查询；本地运行需 Docker 或 Podman，也支持嵌入式模式与自托管服务器；另有托管云服务。定位场景为 agent 长期记忆、GraphRAG/混合 RAG 与内部知识图谱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图、向量、BM25 三类检索可在同一条查询中组合
- 向量检索可被图遍历预过滤，限定在关联节点范围内
- 提供嵌入式模式、本地/自托管服务器（内存/磁盘/S3 兼容对象存储）与托管云三种部署方式
- helix chef 安装查询技能与文档 MCP 并移交给编码 agent 构建应用

## 适用场景

- 为 agent 应用提供长期记忆存储与检索
- 搭建 GraphRAG 或混合 RAG 检索层
- 构建关联文档、人员、工具与决策的内部知识图谱
- 用一条查询同时做图遍历、向量相似与关键词检索

## 场景标签

`Agent 记忆` `知识图谱` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L17: HelixDB is an open-source (Apache 2.0) graph database with native vector search and BM25
> L179: Memory and retrieval for AI applications: long-term agent memory, GraphRAG and hybrid RAG, and
> L185: No. Vectors are properties on nodes and edges, indexed natively, so embeddings, relationships and

## 星数曲线

```mermaid
xychart-beta
    title "HelixDB/helix-db 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 6224 --> 6356
    line [6235, 6274, 6281, 6282, 6287, 6290, 6294, 6296, 6298, 6301, 6305, 6304, 6308, 6309, 6311, 6313, 6315, 6324, 6323, 6327, 6329, 6335, 6343, 6345, 6345]
```

2026-11-07 6,235 → 2026-12-07 6,345（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f8ab775ab8a1` · [字段定义](../../DATASET.md)*
