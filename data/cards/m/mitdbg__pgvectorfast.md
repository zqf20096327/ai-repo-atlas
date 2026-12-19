# mitdbg/pgvectorfast

⭐ 30 · C · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/mitdbg/pgvectorfast) · 组织维护

**为 pgvector 加速向量检索的 PostgreSQL 扩展**

基于 pgvector 的 PostgreSQL 扩展，通过替换共享缓冲管理器为 Calico 缓冲池来加速向量相似度检索与分析查询。保持与 pgvector 全部数据类型（vector/halfvec/bit/sparsevec）、距离算子和索引类型（hnsw/ivfflat）的 SQL 与磁盘兼容，适用于未修改的 PostgreSQL 18/19 服务器。关键机制包括数组式页翻译与前缀缓存、无锁乐观读、HNSW 分组预取（CPU prefetch + PostgreSQL AIO/io_uring 异步读）。要求 Linux x86-64、非 LTO 构建的 PostgreSQL 及调试符号；重启后需重新激活缓冲池。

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

- 兼容 pgvector 全部数据类型、距离算子与 hnsw/ivfflat 索引
- 替换 PostgreSQL 缓冲管理器为 Calico 缓冲池
- 无锁乐观读与 HNSW 分组预取（CPU prefetch + AIO/io_uring）
- 提供 Docker 镜像、Debian APT 包、PGXN 与源码四种安装方式

## 适用场景

- 在 PostgreSQL 中加速 RAG 应用的向量相似度检索
- 对超出内存规模的向量索引执行低延迟 HNSW 查询
- 提升 PostgreSQL 向量数据上的分析扫描与连接速度

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L2:  pgvectorfast is a high-performance drop-in enhancement for pgvector that accelerates vector similarity search and a
> L4: Based on pgvector, pgvectorfast is a standard PostgreSQL extension on unmodified PostgreSQL 18 and 19 servers for fa
> L56: Prebuilt `postgresql-18-pgvectorfast` packages for Linux x86-64 (`amd64`) are published for Debian 12 (`bookworm`) 

## 星数曲线

```mermaid
xychart-beta
    title "mitdbg/pgvectorfast 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-19"]
    y-axis "stars" 20 --> 31
    line [21, 23, 24, 26, 28, 30, 30]
```

2026-11-20 21 → 2026-12-19 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `482f33cc5f3a` · [字段定义](../../DATASET.md)*
