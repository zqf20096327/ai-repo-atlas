# kividbio/kividb

⭐ 1,326 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/kividbio/kividb) · [官网](https://kividb.io) · 组织维护 · 中文 README

**面向 AI 与实时应用的 Redis 协议兼容内存数据库，内置向量检索**

Rust 编写的多线程内存键值数据库，实现 RESP2/RESP3 协议，现有 Redis 客户端与 redis-cli 可不改配置直接使用。数据类型覆盖 strings/lists/hashes/sets/sorted sets/streams 等，内置 Redis Stack 风格的 FT.* 全文、标签、数值与向量（FLAT/HNSW）检索，以及 JSON、时序与概率数据结构。提供快照与可选 AOF 持久化、主从复制、cluster 模式与 Sentinel 支持。默认监听 6380 端口可与 Redis 并行运行；Lua 脚本与 TLS 仅在特定构建变体中提供。AGPL-3.0 许可。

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

- 兼容 Redis 协议（RESP2/RESP3），现有 Redis 客户端无需改动
- 内置 Redis Stack 风格 FT.* 命令：全文、tag、数值、向量（FLAT/HNSW）与混合检索
- 支持快照与可选 AOF 持久化、复制、cluster 与 Sentinel
- 提供 apt/dnf/brew/cargo/Docker 多种安装途径，容器镜像为 distroless

## 适用场景

- 以向量检索能力支撑 AI 应用的嵌入存储与查询
- 在不修改现有 Redis 客户端代码的情况下更换内存数据库
- 让 Redis 与本产品在同一台机器上并行运行（默认 6380 端口）
- 在 Kubernetes 中通过官方 operator 部署与运维

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: KiviDB: the in-memory database for AI and real-time apps. Redis-compatible, vector search built in.
> L18: libraries work unchanged, and it has full-text and vector search built in. It runs every
> L102: - **Search and vectors**: Redis Stack–style `FT.*` commands for full-text, tag, numeric,

## 星数曲线

```mermaid
xychart-beta
    title "kividbio/kividb 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1065 --> 2225
    line [1161, 1204, 1244, 1287, 1335, 1378, 1402, 1567, 1595, 1554, 1605, 1717, 1760, 1852, 1982, 2013, 2059, 2060, 2129, 2128, 1744, 1746, 1806, 1810, 1311]
```

2026-11-19 1,161 → 2026-12-18 1,311（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `88dc1b10d911` · [字段定义](../../DATASET.md)*
