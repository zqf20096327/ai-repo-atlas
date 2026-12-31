# Rana718/FyroDB

⭐ 231 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Rana718/FyroDB) · [官网](https://fyrodb.vercel.app/) · 个人维护

**给需要 Redis 兼容缓存与 Postgres 查询加速的开发者的内存数据库**

用 Rust 编写的内存多模型数据库与查询加速缓存，实现 Redis RESP2/RESP3 线协议，可配合现有 Redis 客户端使用。采用 thread-per-core 模型、分片无锁哈希表、seqlock 乐观读与 EBR 内存回收。除键值操作外内置 HNSW 向量检索、JSON 文档存储、概率数据结构，以及支持 PostgreSQL 线协议的缓存代理（默认关闭，需配置开启）。关键限制：仅支持其声明的命令子集，HyperLogLog 内部格式与 Redis 不互通。提供 Docker 镜像与源码构建两种部署方式，核心并发不变量使用 Verus 做形式化验证。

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

- Redis RESP2/RESP3 协议兼容，支持 redis-py/ioredis/go-redis/redis-rs 等标准客户端
- HNSW 向量检索（cosine/L2/IP 距离，SIMD 加速，SQ8 标量量化）与 JSON 文档存储
- PostgreSQL 线协议缓存代理，表感知缓存失效，可直接对接现有 Postgres 驱动
- RDB 快照与 AOF 双持久化，16,384 槽位分布式集群

## 适用场景

- 作为现有 Redis 客户端的后端替换缓存层
- 为 PostgreSQL 数据库前置只读/读写查询缓存加速
- 存储并检索向量做相似度搜索
- 需要 JSON 文档与概率结构（Bloom/Cuckoo/Top-K）的内存数据场景

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L37: - **📄 Native JSON, Probabilistic & AI Primitives**: RFC-8259 JSON documents (`JSON.*`), Bloom/Cuckoo/CMS/Top-K sket
> L29: - **PostgreSQL Acceleration Proxy**: An intelligent read-through/write-through caching layer that speaks the Postgr

## 星数曲线

```mermaid
xychart-beta
    title "Rana718/FyroDB 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 167 --> 236
    line [172, 194, 210, 214, 216, 217, 218, 220, 222, 225, 226, 227, 228, 229, 230, 231, 231]
```

2026-12-01 172 → 2026-12-31 231（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `67820b281060` · [字段定义](../../DATASET.md)*
