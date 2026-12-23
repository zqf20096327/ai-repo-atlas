# bytebase/dbhub

⭐ 4,177 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bytebase/dbhub) · [官网](https://dbhub.ai) · 组织维护

**让 MCP 客户端连接并查询多种数据库的 MCP 服务器**

DBHub 是一个轻量级 MCP 服务器，通过单一进程让 MCP 兼容客户端连接并探索多种数据库：默认仅提供 execute_sql 与 search_objects 两个工具，可按需开启 explain_sql、health_check 及自定义 SQL 工具。支持只读模式、行数限制、查询超时等防护，并提供 SSH 隧道与 SSL/TLS 加密。附带内置 Web 工作台可直接执行查询与查看请求轨迹。通过 npx、Claude Code/Codex 插件、Docker 镜像或 MCP Bundle 分发，开发需 Node.js ≥ 22.5.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认仅 2 个工具、定义共 261 token，主打节省上下文窗口
- 单接口连接 PostgreSQL、MySQL、SQL Server、Oracle、MariaDB、SQLite、ClickHouse、DuckDB
- 只读模式、行数限制与查询超时防护，支持 SSH 隧道与 SSL/TLS
- 内置 Workbench Web 界面，无需 MCP 客户端即可执行查询

## 适用场景

- 本地开发时用 Claude Code 等客户端做 schema 探索与查询调试
- 给非技术同事暴露只读的数据库视图
- 用一个进程替代每库一个的多个 MCP 服务器
- 生产环境只读诊断并防止失控查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: DBHub is a minimal MCP server: token-efficient, zero-dependency, and just two tools by default with opt-in extras. 
> L19: - **Multi-Database**: PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, ClickHouse, SQLite, and DuckDB (local files, 
> L79: npx @bytebase/dbhub@latest --transport http --port 8080 --dsn "postgres://user:password@localhost:5432/dbname?sslmo

## 星数曲线

```mermaid
xychart-beta
    title "bytebase/dbhub 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3908 --> 4201
    line [3932, 3963, 3992, 3997, 4006, 4014, 4022, 4028, 4039, 4049, 4067, 4071, 4075, 4088, 4112, 4120, 4125, 4126, 4131, 4144, 4148, 4157, 4162, 4163, 4173, 4177]
```

2026-11-24 3,932 → 2026-12-23 4,177（+245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8440015d8d24` · [字段定义](../../DATASET.md)*
