# kividbio/kividb

⭐ 1,110 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/kividbio/kividb) · [官网](https://kividb.io) · 组织维护 · 中文 README

**为 Redis/Valkey 用户提供兼容替代的内存数据库，内置全文与向量搜索**

用 Rust 编写的多线程内存键值数据库，讲 Redis 协议（RESP2/RESP3），现有 Redis 客户端与 redis-cli 无需改动即可连接；兼容 Redis 8.10 数据类型命令，并内置 Redis Stack 风格的 FT.* 全文、向量搜索，以及 JSON、时间序列、概率类型、Lua 脚本、复制与集群、ACL/TLS 等能力。提供 apt/dnf/brew/cargo/Docker 安装与 GitHub Actions。默认监听 6380，可与 Redis 并存运行；许可证为 AGPL-3.0。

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

- Redis 协议兼容（RESP2/RESP3），redis-cli 与现有客户端可直接使用
- 内置 FT.* 全文与 FLAT/HNSW 向量搜索、JSON 与时间序列命令
- 快照加可选 AOF 持久化，支持复制、集群与 Sentinel
- 提供 apt/dnf/brew/cargo/Docker 与 GitHub Actions 安装途径

## 适用场景

- 替换现有 Redis 缓存与键值存储而无需改客户端代码
- 为 AI 应用提供带向量搜索的内存数据库
- 在 CI 中通过 GitHub Actions 测试与该数据库的兼容性
- 需要 Lua 脚本、集群与 Sentinel 的生产部署

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L16: **KiviDB** is a fast, multi-threaded alternative to Redis® and Valkey, written in Rust. It
> L114: - **Search and vectors**: Redis Stack–style `FT.*` commands for full-text, tag, numeric,

## 星数曲线

```mermaid
xychart-beta
    title "kividbio/kividb 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1009 --> 2230
    line [1567, 1595, 1554, 1605, 1717, 1760, 1852, 1982, 2013, 2059, 2060, 2129, 2128, 1744, 1746, 1806, 1810, 1311, 1326, 1375, 1373, 1116, 1118, 1126, 1110, 1110]
```

2026-11-27 1,567 → 2026-12-26 1,110（-457）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `01ec9ed558a4` · [字段定义](../../DATASET.md)*
