# clement-tourriere/dbcrust

⭐ 95 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/clement-tourriere/dbcrust) · [官网](https://clement-tourriere.github.io/dbcrust/) · 个人维护

**面向开发者的多数据库 CLI/桌面客户端，代理层让 AI 查库不接触密码**

以 Rust 为核心的终端与桌面数据库客户端，通过 URL 或文件路径连接 PostgreSQL、MySQL、SQLite、ClickHouse、MongoDB、Elasticsearch 等数据库及 Parquet/CSV/JSON 文件。关键机制是 broker 代理：AI agent 以别名发起查询，代理持有密码并执行，密码不交给 agent，默认只读、限 500 行/8 MiB/30 秒超时，并按语句哈希记录日志。附带 schema 感知的 psql 风格补全、Python API、Django N+1 分析器，以及需手动开启的内建 NL→SQL 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- broker 代理让 AI agent 查库不接触密码，支持只读与查询限制（500 行/8 MiB/30 秒）
- 支持 PostgreSQL/MySQL/SQLite/ClickHouse/MongoDB/Elasticsearch 等 12+ 数据源及 Parquet/CSV/JSON 文件
- 原生桌面应用含 schema 浏览器、SQL 编辑器与 EXPLAIN 可视化，与 CLI 共享连接配置
- 密码存于系统钥匙串或 Argon2id+AES-256-GCM 加密文件

## 适用场景

- 让 Claude Code 等 agent 安全查询生产库而不暴露连接串
- 终端里跨多种数据库执行带补全的交互查询
- 直接用 SQL 查询本地 Parquet/CSV/JSON 文件
- 排查 Django 项目的 N+1 查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: A database client for the terminal and the desktop, with a broker that lets AI agents query your databases without e
> L59: Give your agent a name like `prod` instead of a connection string. DBCrust's broker holds the password, runs the qu
> L107: - **Built-in AI:** type `?? top customers this year` to get SQL you approve before it runs. It is off until you se

## 星数曲线

```mermaid
xychart-beta
    title "clement-tourriere/dbcrust 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-12-02", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 91 --> 96
    line [92, 93, 94, 95, 95]
```

2026-11-18 92 → 2026-12-17 95（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a2e1e910a5f3` · [字段定义](../../DATASET.md)*
