# grc-iit/chronolog

⭐ 15 · C++ · BSD-2-Clause · 推送 2027-01-01 · [GitHub](https://github.com/grc-iit/chronolog) · [官网](https://chronolog.dev) · 组织维护

**面向 HPC 与日志负载的分布式分层共享日志存储系统**

ChronoLog 是分布式、分层的共享日志存储系统，以物理时间对日志条目做分布与全序，去中心化时序器，写入与查询路径独立扩展。存储分 fast/capacity 多层自动流转，写入先落 ChronoKeeper 的 WAL 再确认，归档到共享文件系统，支持 RDMA/TCP 多写多读。插件层提供 SQL 式查询、键值存储、流式、pub/sub、Grafana 可视化、LDMS 遥测接入及面向 LLM 的 MCP server。提供 tarball/DEB/RPM/Docker/源码五种分发方式，Linux x86_64 预编译包开箱可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无中心时序器：物理时间分区支撑并行写入
- 分层存储与层间持久交接（ChronoKeeper→ChronoGrapher）
- 插件层含 MCP server、SQL 查询、KV、pub/sub、Grafana
- RDMA/TCP 上的多写多读并发访问

## 适用场景

- HPC 集群监控与大规模遥测数据采集
- 需要全局有序、无缺口回放的事件流存储
- 部署 Docker 单/多节点日志基础设施
- 通过 MCP server 接入 LLM 工作流

## 场景标签

 · 领域:基础设施/分布式存储

## 证据(README 行号)

> L12:  Distributed Shared Tiered Log Store
> L35: A pluggable serving layer lets custom services run directly on the log. Shipping plugins cover SQL-like queries, ke

## 星数曲线

```mermaid
xychart-beta
    title "grc-iit/chronolog 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0e888da738d9` · [字段定义](../../DATASET.md)*
