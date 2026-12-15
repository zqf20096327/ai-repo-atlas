# wannabespace/tamery

⭐ 1,472 · TypeScript · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/wannabespace/tamery) · [官网](https://tamery.app) · 组织维护

**给开发者与 AI agent 使用的桌面/网页数据库客户端**

Tamery 是一款桌面与网页版数据库客户端，支持 PostgreSQL、MySQL、MariaDB、SQL Server、Oracle、ClickHouse、MongoDB、SQLite、DuckDB 等多种数据库的连接与查询。核心功能包括表格浏览编辑、带 schema 自动补全的查询编辑器、schema 可视化、SSH 隧道与加密连接。AI 部分：写/解释/修复 SQL 的助手（写操作需确认），以及内置 MCP server 使 Claude Code、Cursor 等 agent 按权限查询数据库。基础功能免费，完整 AI 助手为 Pro 付费功能；亦可从源码自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP server，agent 可按连接级权限（只读/写入前询问等）查询数据库
- AI 助手生成、解释、修复 SQL，写数据需确认或经 Auto 模式检查
- 支持粘贴连接字符串、.env、JDBC URL、psql 命令自动识别连接
- 连接字符串加密，Metadata only 模式不出本机

## 适用场景

- 用一个客户端管理多种数据库的表浏览与查询
- 让 Claude Code/Cursor 等 agent 在权限控制下查询数据库
- 通过 AI 助手生成和修正 SQL

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L35: - Table browser. Sort, filter, edit right in the cell.
> L37: - AI assistant that writes, explains and fixes SQL. It changes data only after you approve, or in Auto mode after a
> L41: - MCP server. Claude Code, Cursor and other agents can query your databases. Each connection decides: not shared, r

## 星数曲线

```mermaid
xychart-beta
    title "wannabespace/tamery 星数(近 8 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-15"]
    y-axis "stars" 1468 --> 1476
    line [1469, 1470, 1471, 1473, 1475, 1474, 1472, 1472]
```

2026-11-16 1,469 → 2026-12-15 1,472（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `5ae5ca03f24b` · [字段定义](../../DATASET.md)*
