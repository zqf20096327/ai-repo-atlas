# oceanbase/oceanbase

⭐ 10,502 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/oceanbase/oceanbase) · [官网](https://en.oceanbase.com) · 组织维护 · 中文 README

**为开发者提供分布式关系型数据库，支持 HTAP 与 MySQL 兼容**

由蚂蚁集团开发的分布式关系型数据库，基于通用服务器集群与 Paxos 协议，提供高可用与线性扩展能力，不依赖特定硬件架构。关键特性包括单集群支持 1500 节点与 PB 级数据、TPC-C/TPC-H 性能数据、HTAP 实时分析、RPO=0 与 RTO<8s，以及 MySQL 兼容迁移。部署方式提供 Linux 一键安装脚本、Docker 镜像与 Kubernetes operator，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Paxos 协议的分布式架构，RPO=0、RTO<8s
- 支持 HTAP 实时分析，MySQL 兼容迁移
- 提供 all-in-one 脚本、Docker 镜像、Kubernetes operator 多种部署方式
- 单集群支持 1500 节点、PB 数据

## 适用场景

- 需要高可用与水平扩展的 OLTP/OLAP 混合负载场景
- 从 MySQL 迁移现有业务数据库
- 在 Kubernetes 集群中部署管理数据库实例

## 场景标签

 · 领域:数据库/基础软件

## 证据(README 行号)

> L33: **OceanBase Database** is a distributed relational database. It is developed entirely by Ant Group. The OceanBase D
> L44: - **Real-time Analytics**: supports HTAP without additional cost.

## 星数曲线

```mermaid
xychart-beta
    title "oceanbase/oceanbase 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10443 --> 10507
    line [10448, 10456, 10460, 10462, 10464, 10463, 10468, 10471, 10474, 10473, 10475, 10477, 10478, 10479, 10480, 10482, 10483, 10484, 10485, 10490, 10492, 10494, 10495, 10501, 10502]
```

2026-12-02 10,448 → 2027-01-01 10,502（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5838a00f6a8b` · [字段定义](../../DATASET.md)*
