# kividbio/kividb

⭐ 1,111 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/kividbio/kividb) · [官网](https://kividb.io) · 组织维护 · 中文 README

**面向 AI 与实时应用的 Redis 兼容内存数据库，内置向量搜索**

用 Rust 编写的多线程内存键值数据库，实现 RESP2/RESP3 协议，现有 Redis 客户端与 redis-cli 可直接使用；核心命令覆盖 Redis 8.10 的字符串、列表、哈希、集合、流等类型，并内置 Redis Stack 风格的 FT.* 全文/向量（FLAT/HNSW）搜索、JSON、时间序列与概率类型命令。支持快照与可选 AOF 持久化、主从复制、集群模式、Sentinel、ACL 与 TLS，默认监听 6380 端口可与 Redis 并行运行。README 提供裸金属基准数据并注明其落后场景见 PERFORMANCE.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 RESP2/RESP3 协议，Redis 客户端无需改动即可使用
- 内置 FT.* 全文/标签/数值/地理/向量搜索（FLAT/HNSW）与混合搜索
- 支持复制、gossip 集群、故障转移、原子槽迁移与 Redis Sentinel
- 提供 apt/dnf/brew/cargo/docker/GitHub Actions 多种部署方式

## 适用场景

- 替换 Redis 做缓存与键值存储，复用现有客户端代码
- 为检索/推荐系统提供内置的向量与全文搜索
- 在 Kubernetes 中通过 operator 运行集群化内存数据库
- 通过 redis_exporter 与 Grafana 监控实例运行状态

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L1: KiviDB: the in-memory database for AI and real-time apps. Redis-compatible, vector search built in.
> L16: **KiviDB** is a fast, multi-threaded alternative to Redis® and Valkey, written in Rust. It
> L114: - **Search and vectors**: Redis Stack–style `FT.*` commands for full-text, tag, numeric,

## 星数曲线

```mermaid
xychart-beta
    title "kividbio/kividb 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 994 --> 2232
    line [1760, 1852, 1982, 2013, 2059, 2060, 2129, 2128, 1744, 1746, 1806, 1810, 1311, 1326, 1375, 1373, 1116, 1118, 1126, 1110, 1097, 1098, 1103, 1111, 1111]
```

2026-12-03 1,760 → 2027-01-02 1,111（-649）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2393f61290a7` · [字段定义](../../DATASET.md)*
