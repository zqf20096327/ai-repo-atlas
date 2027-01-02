# kividbio/kividb

⭐ 1,111 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/kividbio/kividb) · [官网](https://kividb.io) · 组织维护 · 中文 README

**给需要 Redis 兼容与向量检索的实时/AI 应用的高性能内存数据库**

用 Rust 编写的多线程内存键值数据库，实现 RESP2/RESP3 协议，官方文档称现有 Redis 客户端与 redis-cli 无需改动即可连接。默认监听 6380 端口以支持与 Redis 并存，开启保护模式，默认需密码或绑定地址才能远程连接。内置 FT.* 全文/标签/数值/向量（FLAT、HNSW）搜索、JSON 与时间序列命令、概率数据类型、快照与可选 AOF 持久化、复制/集群/Sentinel、ACL 与 TLS、Lua 脚本（lua/full 构建）。提供 apt/dnf/brew/cargo/Docker 及 GitHub Actions 安装途径，另提供 Kubernetes operator。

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

- 兼容 Redis 8.10 数据类型与命令，支持 RESP2/RESP3
- 内置 Redis Stack 风格 FT.* 全文与向量（FLAT/HNSW）搜索
- 提供快照与可选 AOF 持久化、复制、集群与 Sentinel
- apt/dnf/brew/cargo/Docker 多渠道安装，带 systemd 服务与 K8s operator

## 适用场景

- 替代现有 Redis 实例做缓存与键值存储
- 为 AI/实时应用提供内置向量与全文检索
- 需要多线程分片与持久化的高吞吐键值场景
- 在 CI 中用 GitHub Actions 拉起测试实例

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: **KiviDB** is a fast, multi-threaded alternative to Redis® and Valkey, written in Rust. It
> L114: - **Search and vectors**: Redis Stack–style `FT.*` commands for full-text, tag, numeric,
> L132: - **Kubernetes**: the KiviDB operator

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d61dfc9321a1` · [字段定义](../../DATASET.md)*
