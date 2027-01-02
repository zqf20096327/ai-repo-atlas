# structured-world/coordinode

⭐ 10 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/structured-world/coordinode) · [官网](https://docs.coordinode.com) · 个人维护

**面向 AI 与 GraphRAG 的图+向量+全文混合检索数据库**

Rust 编写的单二进制事务型引擎，将图数据库、向量数据库与全文检索合为一体，用 OpenCypher 兼容语法在一条查询里混合图遍历、向量相似度与 BM25 排序，跨三者提供 MVCC 快照隔离。提供 gRPC、REST 接口与 Rust 内嵌库，支持 Raft 复制集群与 mTLS。面向构建 GraphRAG、反欺诈、推荐系统的开发者；同时明确列出尚不具备的能力：Bolt 协议、APOC、超内存向量索引与水平分片（分片属企业版）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单条查询混合图遍历、向量相似度与 BM25，作为一个流水线规划执行
- MVCC 快照隔离覆盖边、嵌入与文本索引
- 单二进制运行，无 JVM 与 C 依赖，开源版含 Raft 集群复制
- 提供 Rust 内嵌引擎 coordinode-embed 与 gRPC/REST 双接口

## 适用场景

- 为 GraphRAG 应用提供知识图谱+向量+文本的混合检索
- 反欺诈与威胁情报中基于设备共享图与行为嵌入的关联分析
- 用单引擎替换图+向量+搜索的多数据库栈
- 社交推荐中图遍历与语义相似度联合查询

## 场景标签

`知识图谱` `向量数据库` `推荐系统` · 领域:知识与检索

## 证据(README 行号)

> L8: **The graph-native hybrid retrieval engine for AI and GraphRAG.** A graph database, a vector database and a full-tex
> L65: - **GraphRAG and knowledge retrieval**: traverse a knowledge graph, filter by embedding similarity, rank by text re

## 星数曲线

```mermaid
xychart-beta
    title "structured-world/coordinode 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d120d5ff799d` · [字段定义](../../DATASET.md)*
