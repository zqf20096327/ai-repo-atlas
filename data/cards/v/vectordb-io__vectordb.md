# vectordb-io/vectordb

⭐ 48 · Rust · MIT · 推送 2026-11-18 · [GitHub](https://github.com/vectordb-io/vectordb) · [官网](https://vectordb.io/) · 个人维护 · 中文 README

**为语义搜索与 RAG 提供向量存储检索的 Rust 向量数据库**

用 Rust 实现的独立向量数据库，提供可嵌入引擎、HTTP 服务、事务持久化与标量过滤。数据模型与 REST v2 请求风格受 Milvus 启发，支持多数据库/集合/分区/别名管理、Float/SparseFloat/Binary 向量、FLAT/IVF_FLAT/HNSW 索引、RRF 与加权融合搜索、快照备份与 JSONL 导入导出，并带 Bearer 认证与 Prometheus 计数。当前 0.1.0 Alpha：分布式运行时为实验性，多主机高可用未完成，嵌入向量需应用自行生成提交。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三种使用形态：HTTP 服务、嵌入式 Python 包（vectordb_io）、嵌入式 Rust 引擎
- HNSW/IVF_FLAT/FLAT 索引，COSINE/IP/L2/HAMMING/JACCARD 距离
- SQLite WAL FULL 同步持久化，支持崩溃恢复、快照备份与独占进程锁
- Bearer 认证、请求限流队列、健康检查与 Prometheus 计数

## 适用场景

- 为 RAG 应用存储与检索文档向量
- 在应用内嵌入向量检索引擎，无需外部数据库服务
- 带标量过滤的相似度搜索与多向量融合排序

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **Status: 0.1.0 Alpha.** Inspired by the Milvus data model and REST v2 request style, VectorDB implements a usable s
> L38: Embeddings are not generated automatically; applications must generate and submit vectors. The database logic, filt

## 星数曲线

```mermaid
xychart-beta
    title "vectordb-io/vectordb 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-10 48 → 2026-12-09 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ff3024761ae0` · [字段定义](../../DATASET.md)*
