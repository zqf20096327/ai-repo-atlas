# Rana718/FyroDB

⭐ 234 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Rana718/FyroDB) · [官网](https://fyrodb.vercel.app/) · 个人维护

**给开发者提供 Redis 兼容内存 KV 存储与 PostgreSQL 缓存代理**

FyroDB 是 Rust 编写的内存多模型数据库与查询加速缓存，讲 Redis RESP2/RESP3 协议，可配合现有 Redis 客户端使用。支持 KV、列表、哈希、流、Geo、Lua 事务等命令集，并原生集成 HNSW 向量搜索、JSON 文档存储、概率草图与 AI 语义缓存命令，以及表感知失效的 PostgreSQL wire 协议缓存代理。持久化提供 RDB 快照与 AOF，集群支持 16,384 槽位的主从复制。安装提供 Docker 镜像与源码构建两条路径，代理模式默认关闭。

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

- Redis RESP2/RESP3 协议兼容，支持 redis-py、ioredis、go-redis、redis-rs 客户端
- HNSW 向量搜索（cosine/L2/IP，SIMD 加速）与 RFC-8259 JSON 文档命令
- PostgreSQL 缓存代理：写穿透与表感知失效，零代码接入标准驱动
- RDB v5 + AOF 双持久化；thread-per-core 与分片无锁哈希表

## 适用场景

- 在 PostgreSQL 前部署读缓存代理加速 SQL 查询
- 用现有 Redis 客户端接入内存 KV 存储
- 存储并检索向量做相似度搜索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L24: **FyroDB** is a high-performance in-memory database and caching layer built in Rust. It speaks the Redis® RESP2 and
> L31: - **PostgreSQL Acceleration Proxy**: An intelligent read-through/write-through caching layer that speaks the Postgr
> L41: - **🐘 PostgreSQL Query Cache Proxy**: Transparently intercepts SQL queries in front of Postgres, returning cache hi

## 星数曲线

```mermaid
xychart-beta
    title "Rana718/FyroDB 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 208 --> 233
    line [210, 214, 216, 217, 218, 220, 222, 225, 226, 227, 228, 229, 230, 231, 231]
```

2026-12-03 210 → 2027-01-02 231（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3425d4207fa0` · [字段定义](../../DATASET.md)*
