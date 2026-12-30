# mitdbg/pgvectorfast

⭐ 30 · C · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/mitdbg/pgvectorfast) · [官网](https://mitdbg.github.io/pgvectorfast/) · 组织维护

**为 pgvector 提供缓冲池加速的 Postgres 向量搜索扩展**

基于 pgvector 的 PostgreSQL 扩展，通过替换共享缓冲管理器为 Calico 缓冲池加速向量相似度搜索与分析查询；保持与 pgvector 全部数据类型、距离算子和索引类型的 SQL 及磁盘兼容。针对高维（dim≥256）HNSW 搜索引入 MorphCache 自适应量化缓存，无需重建索引或改表。支持 PostgreSQL 18/19，提供 Docker、APT、PGXN 与源码四种安装方式，经 shared_preload_libraries 预加载并在重启后需 CALL calico.activate() 激活。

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

- 与 pgvector 数据类型/距离算子/索引类型完全兼容，直接替换安装
- Calico 缓冲池：数组式页翻译、无锁乐观读、负载感知组预取
- MorphCache 自适应精度量化缓存与内存压力自适应（dim≥256）
- 提供 calico.optimistic_reads、hnsw.enable_prefetch 等会话级配置参数

## 适用场景

- 在现有 PostgreSQL 18/19 上加速 pgvector 向量相似度搜索
- 低内存（2 GiB）环境下的高维向量检索
- 为 RAG 与 agent 应用提供 PostgreSQL 内的向量检索后端
- 对混合过滤查询（如 ArXiv filtered search）做吞吐优化

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L4:  pgvectorfast is a high-performance drop-in enhancement for pgvector that accelerates vector similarity search and a
> L7: Based on pgvector, pgvectorfast is a standard PostgreSQL extension on unmodified PostgreSQL 18 and 19 servers for fa
> L29: pgvectorfast replaces PostgreSQL's shared buffer manager with the **Calico** buffer pool (*Making Array-Based Trans

## 星数曲线

```mermaid
xychart-beta
    title "mitdbg/pgvectorfast 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-30"]
    y-axis "stars" 27 --> 31
    line [28, 30, 30]
```

2026-12-01 28 → 2026-12-30 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `91aefca18864` · [字段定义](../../DATASET.md)*
