# Rana718/FyroDB

⭐ 230 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Rana718/FyroDB) · [官网](https://fyrodb.vercel.app/) · 个人维护

**Redis 协议兼容的内存 KV 数据库与 PostgreSQL 缓存代理**

Rust 编写的内存多模型数据库与查询加速缓存层：讲 Redis RESP2 协议，可搭配现有 Redis 客户端；采用 thread-per-core 与分片无锁哈希表、seqlock 读取和 EBR 内存回收。原生提供 HNSW 向量相似搜索、JSON 文档存储、概率草图、Redis 集群模式、RDB/AOF 持久化，并可作 PostgreSQL 协议缓存代理，按表感知失效缓存查询。关键并发不变式经 Verus 形式化验证，提供 Docker 镜像与源码构建两种启动方式。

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

- Redis RESP2 线协议兼容，支持 redis-py/ioredis/go-redis 等标准客户端
- 原生 HNSW 向量搜索（cosine/L2/IP，SQ8 量化，AVX-512/AVX2/NEON SIMD）
- PostgreSQL 缓存代理模式：表感知自动失效、零代码改动接入
- thread-per-core 架构，RDB+AOF 双持久化与 16,384 槽分布式集群

## 适用场景

- 替代现有 Redis 实例承载缓存与 KV 负载
- 在 PostgreSQL 前部署读写穿透缓存加速查询
- 为应用提供向量相似搜索与 JSON 文档存储
- 需要 Lua 脚本、事务、Stream 等命令集的缓存场景

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L22: **FyroDB** is a high-performance in-memory database and caching layer built in Rust. It speaks the Redis® RESP2 wir
> L37: - **📄 Native JSON, Probabilistic & AI Primitives**: RFC-8259 JSON documents (`JSON.*`), Bloom/Cuckoo/CMS/Top-K sket
> L29: - **PostgreSQL Acceleration Proxy**: An intelligent read-through/write-through caching layer that speaks the Postgr

## 星数曲线

```mermaid
xychart-beta
    title "Rana718/FyroDB 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 65 --> 245
    line [80, 103, 107, 112, 172, 194, 210, 214, 216, 217, 218, 220, 222, 225, 226, 227, 228, 229, 230, 230]
```

2026-11-26 80 → 2026-12-25 230（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6135a7cafc76` · [字段定义](../../DATASET.md)*
