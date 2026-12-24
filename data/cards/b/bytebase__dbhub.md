# bytebase/dbhub

⭐ 4,190 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bytebase/dbhub) · [官网](https://dbhub.ai) · 组织维护

**把 MCP 客户端接入多种数据库的 MCP 服务器**

DBHub 是 Bytebase 开发的 MCP 服务器，通过单一端点把 Claude Code、Codex、Cursor 等 MCP 客户端连接到 PostgreSQL、MySQL、TiDB、DuckDB、MongoDB 等数据库。默认提供 schema 探索与 SQL 执行两个工具，可在 dbhub.toml 中配置多数据源、SSH 隧道、TLS、查询限制与参数化自定义工具，并内置无需 MCP 客户端的 Web Workbench。通过 npx、Docker 镜像、MCP Bundle 或 Claude Code/Codex 插件安装，源码开发需 Node.js >= 22.5.0。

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

- 单一端点连接多种数据库，默认提供 schema 探索与 SQL 执行两个工具
- 支持在 dbhub.toml 定义参数化自定义 SQL 工具、SSH 隧道、TLS 与查询限制
- 内置 Web Workbench，可执行查询、运行自定义工具并查看请求追踪
- 提供 npm、Docker、MCP Bundle 与 Claude Code/Codex 插件多种安装方式

## 适用场景

- 在编辑器中探索数据库 schema 并调试查询
- 以只读查询、行数限制和超时排查生产问题
- 把参数化报表暴露为自定义工具而不开放任意 SQL 权限

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: DBHub is a minimal MCP server that connects agents and applications to multiple databases through one endpoint. By d
> L5:  DBHub connects MCP clients such as Claude Code, Codex, and Cursor to databases including PostgreSQL, MySQL, TiDB, D

## 星数曲线

```mermaid
xychart-beta
    title "bytebase/dbhub 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3942 --> 4198
    line [3963, 3992, 3997, 4006, 4014, 4022, 4028, 4039, 4049, 4067, 4071, 4075, 4088, 4112, 4120, 4125, 4126, 4131, 4144, 4148, 4157, 4162, 4163, 4173, 4177, 4177]
```

2026-11-25 3,963 → 2026-12-24 4,177（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d33d7f3e7a9e` · [字段定义](../../DATASET.md)*
