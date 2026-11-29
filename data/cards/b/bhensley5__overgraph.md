# bhensley5/overgraph

⭐ 65 · Rust · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/bhensley5/overgraph) · [官网](https://overgraph.io) · 个人维护

**面向 AI agent 记忆与 RAG 场景的嵌入式图数据库**

OverGraph 是以纯 Rust 编写的嵌入式图数据库，以库形式在进程内运行，无需独立服务或网络调用；内置稠密 HNSW 与稀疏向量索引，可在图邻域内做向量检索。提供 Rust/Node.js/Python 三种原生绑定、函数式 API 与 GQL/Cypher 风格查询语言，支持显式事务、时态边、衰减评分、批处理与图算法（最短路径、Personalized PageRank）。提供预编译二进制，无需 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图结构与向量检索共存于同一引擎，支持图邻域范围向量搜索
- 纯 Rust 内核，Node.js（napi-rs）与 Python（PyO3）原生 FFI 绑定
- 支持 GQL/Cypher 风格查询：MATCH/CREATE/MERGE、聚合、UNION、DDL
- 时态边、衰减评分、显式事务与原子 graph_patch 写操作

## 适用场景

- 存储 AI agent 的对话与工具输出，按语义相似度检索记忆
- 为 RAG 流水线做图增强检索
- 构建知识图谱并做最短路径与结构探索
- 通过图连通模式做反欺诈或推荐

## 场景标签

`Agent 记忆` `知识图谱` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Built for AI agent memory, knowledge graphs, RAG pipelines, and semantic search.
> L12: OverGraph is a graph database that runs inside your process. No server, no network calls, no Docker containers. You

## 星数曲线

```mermaid
xychart-beta
    title "bhensley5/overgraph 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-18", "2026-11-26", "2026-11-29"]
    y-axis "stars" 56 --> 66
    line [58, 59, 60, 57, 61, 62, 63, 64, 65]
```

2026-10-27 58 → 2026-11-29 65（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e289c3445bde` · [字段定义](../../DATASET.md)*
