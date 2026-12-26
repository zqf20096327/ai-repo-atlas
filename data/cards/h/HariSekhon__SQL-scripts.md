# HariSekhon/SQL-scripts

⭐ 492 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HariSekhon/SQL-scripts) · 个人维护

**给 DBA/DevOps 的 100+ 条多数据库 SQL 脚本集**

从 DevOps Bash tools 仓库拆分出的 SQL 脚本集合，覆盖 PostgreSQL、MySQL/MariaDB、Oracle、AWS Athena、Google BigQuery 等。内容分三部分：DevOps/DBA 排查与性能调优查询、计费与 information_schema 分析查询、BigQuery ML 逻辑回归分类与购买预测示例。附带配套 shell 工具：postgres.sh/mysqld.sh 可一键启动 docker 容器并挂载本目录进入 psql/mysql shell，另有 foreach_table、row_counts、Hive/Impala 连接与元数据脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100+ 条脚本覆盖 PostgreSQL、MySQL/MariaDB、Oracle、AWS Athena、BigQuery
- BigQuery ML 逻辑回归分类与购买预测示例
- 配套 shell 工具一键启动 docker 数据库容器并挂载脚本目录
- Hive/Impala 连接、表级遍历与元数据脚本

## 适用场景

- 排查 MySQL/PostgreSQL 的会话、用户权限与查询性能问题
- 用 BigQuery 查询 GCP 账单中最贵的服务与产品
- 在 BigQuery 上跑 ML 分类模型做购买预测
- 批量对 Hive/Impala 表执行模板化统计查询

## 场景标签

 · 领域:数据库/DevOps 工具

## 证据(README 行号)

> L48: Useful SQL scripts, split from DevOps Bash tools, for which this is now a submodule.
> L83:  - analytics/`bigquery_*.sql` - ecommerce queries and BigQuery ML machine learning classification logistic regressi
> L104: You can quickly test the PostgreSQL / MySQL scripts using `postgres.sh` / `mysqld.sh` / `mariadb.sh` in the DevOps

## 星数曲线

```mermaid
xychart-beta
    title "HariSekhon/SQL-scripts 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-04", "2026-12-26"]
    y-axis "stars" 491 --> 494
    line [492, 493, 492, 492]
```

2026-11-27 492 → 2026-12-26 492（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e9b4cd42a9a6` · [字段定义](../../DATASET.md)*
