# Rana718/FyroDB

⭐ 217 · Rust · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Rana718/FyroDB) · [官网](https://fyrodb.vercel.app/) · 个人维护

**给需要 Redis 兼容缓存与向量检索的开发者提供 Rust 内存数据库**

用 Rust 编写的内存多模型数据库与查询加速缓存，采用 thread-per-core 模型、无锁分片哈希表与 epoch 内存回收，关键并发不变量经 Verus 形式化验证。兼容 RESP2/RESP3 协议，现有 Redis 客户端可直接连接；内置 HNSW 向量检索、原生 JSON 文档存储，并可作为 PostgreSQL 线协议缓存代理提供表级失效缓存。支持 RDB/AOF 持久化与基于 Raft 的分布式集群。提供 Docker 镜像与源码构建（需 Rust 1.85+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Redis 线协议兼容（RESP2/RESP3），现有客户端零改动接入
- HNSW 向量相似检索，支持 Cosine/L2/IP 距离与 SQ8 标量量化
- PostgreSQL 线协议缓存代理，带表感知自动失效
- RDB+AOF 双持久化与 16,384 槽 Raft 集群

## 适用场景

- 替代现有 Redis 实例承接缓存与 KV 工作负载
- 为应用中的向量相似搜索提供检索后端
- 作为 PostgreSQL 前置缓存代理加速 SQL 查询
- 存储和查询 JSON 文档数据

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L22: **FyroDB** is a modern, ultra-high-performance in-memory database and caching layer built from the ground up in Rus
> L27: - **Vector Similarity Search**: High-performance HNSW indexing with cosine, Euclidean, and inner-product distance m
> L29: - **PostgreSQL Acceleration Proxy**: An intelligent read-through/write-through caching layer that speaks the Postgr

## 星数曲线

```mermaid
xychart-beta
    title "Rana718/FyroDB 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 61 --> 231
    line [75, 76, 77, 78, 80, 103, 107, 112, 172, 194, 210, 214, 216, 217]
```

2026-11-01 75 → 2026-12-06 217（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `e107877dafdb` · [字段定义](../../DATASET.md)*
