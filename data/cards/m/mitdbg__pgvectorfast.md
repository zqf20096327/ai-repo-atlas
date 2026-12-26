# mitdbg/pgvectorfast

⭐ 30 · C · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/mitdbg/pgvectorfast) · [官网](https://mitdbg.github.io/pgvectorfast/) · 组织维护

**为 Postgres 向量搜索提速的 pgvector 增强扩展**

基于 pgvector 的 PostgreSQL 扩展，用 Calico 共享缓冲池替换默认缓冲管理器，加速向量相似度搜索与分析查询。兼容未修改的 PostgreSQL 18/19，保留 pgvector 全部数据类型、距离算符与索引类型，可在标准 SQL 下运行 HNSW/IVFFlat 查询。核心机制包括数组式页转换与路径缓存、无锁乐观读、按工作负载的邻居页预取（CPU 预取 + io_uring 异步读）。基准部分给出与 pgvector、Chroma、Qdrant 的吞吐对比，并附论文引用条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与 pgvector 完全兼容：vector/halfvec/bit/sparsevec 类型与 hnsw/ivfflat 索引
- Calico 缓冲池：数组式页转换、无锁乐观读、邻居页组预取
- 提供 Docker 镜像、Debian APT 包、PGXN 与源码四种安装方式
- README 附详细基准结果与 BibTeX 引用条目

## 适用场景

- 在 PostgreSQL 中为 RAG 应用提供更快的向量相似度检索
- 对超内存规模的向量索引执行过滤搜索
- 在保留 pgvector SQL 的前提下提升分析扫描与连接性能

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L2:  pgvectorfast is a high-performance drop-in enhancement for pgvector that accelerates vector similarity search and a
> L4: Based on pgvector, pgvectorfast is a standard PostgreSQL extension on unmodified PostgreSQL 18 and 19 servers for fa
> L26: pgvectorfast replaces PostgreSQL's shared buffer manager with the **Calico** buffer pool (*Making Array-Based Trans

## 星数曲线

```mermaid
xychart-beta
    title "mitdbg/pgvectorfast 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-26"]
    y-axis "stars" 27 --> 31
    line [28, 30, 30]
```

2026-11-27 28 → 2026-12-26 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `994743d3b872` · [字段定义](../../DATASET.md)*
