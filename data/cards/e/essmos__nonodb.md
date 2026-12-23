# essmos/nonodb

⭐ 23 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/essmos/nonodb) · [官网](https://nonodb.com) · 个人维护

**面向小型 VM 与边缘设备的 JSON 文档数据库，一个进程覆盖七种数据库角色**

用 Rust 编写的单进程 JSON 文档数据库，定位为小型虚拟机与边缘设备上的 SQLite 式方案。在一个守护进程中提供文档存储（LMDB + 列式分片）、SQL、BM25/模糊全文检索、向量检索、图遍历、时间序列与持久化事件流，并通过可选的 MongoDB wire 端点兼容官方 PyMongo/Node.js/Go 驱动。内置浏览器 GUI、加密备份、主从复制与故障转移、凭据管理与 CI 分支克隆。空闲内存约 5 MB，提供 512 MB–2 GB VM 的小型配置档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Rust 守护进程提供文档、SQL、全文/向量/图/时序/事件流七种角色
- MongoDB 兼容 wire 端点，支持官方 PyMongo、Node.js、Go 驱动
- 空闲内存约 5 MB（1M 文档 + 3 索引），提供 512 MB–2 GB VM 配置档
- 内置 GUI、加密备份（age/restic）、异步复制与自动选举

## 适用场景

- 在小内存 VM 或边缘设备上替代多个独立数据库服务
- 需要文档 API 兼容 MongoDB 驱动但不想部署 MongoDB 的应用
- 单机场景下用 SQL 与 JSON 文档混合查询共享状态
- 在集合上直接构建 BM25 检索与向量检索功能

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L10: NonoDB is the all-in-one JSON document database for small VMs and edge boxes:
> L71: - **Search built in** — BM25 full-text search, fuzzy trigram/Levenshtein search, and exact vector search in the sam
> L44: HTTP/JSON, exposes an optional MongoDB-compatible endpoint for official drivers,

## 星数曲线

```mermaid
xychart-beta
    title "essmos/nonodb 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-24 22 → 2026-12-23 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `9db56814e0c4` · [字段定义](../../DATASET.md)*
