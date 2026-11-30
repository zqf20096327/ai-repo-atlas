# wannabespace/tamery

⭐ 1,473 · TypeScript · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/wannabespace/tamery) · [官网](https://tamery.app) · 组织维护

**面向开发者与 AI Agent 的数据库客户端及 MCP 服务器**

Tamery 是一款桌面与 Web 数据库客户端，支持 PostgreSQL、MySQL、MariaDB、SQL Server、ClickHouse、SQLite、MongoDB、DuckDB 等多种数据库的连接、表浏览与查询编辑。核心机制包括：粘贴连接字符串/.env/JDBC URL 自动识别连接、带 schema 感知补全的查询编辑器、表内直接编辑、SSH 隧道与 SSL、跨设备连接同步（连接串加密）。AI 能力体现为写/解释/修复 SQL 的助手，以及内置 MCP 服务器供 Claude Code、Cursor 等 agent 查询数据库，所有写操作需用户点击确认。日常功能免费，Pro 解锁完整 AI 助手；不接受 pull request，仅通过 issue 收集反馈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 PostgreSQL/MySQL/MSSQL/ClickHouse/SQLite/MongoDB/DuckDB 等多数据库连接
- 内置 MCP 服务器，Claude Code、Cursor 等 agent 可查询数据库，写操作需确认
- AI 助手生成、解释与修复 SQL，改动数据前先询问
- 连接串加密，Metadata only 模式下不离开本机

## 适用场景

- 用一个客户端管理多种数据库连接并浏览、编辑表数据
- 让 Claude Code/Cursor 等 agent 通过 MCP 安全查询我的数据库
- 在离线环境使用，恢复联网后自动同步连接配置

## 场景标签

 · 领域:开发者工具/数据库

## 证据(README 行号)

> L3: _The AI-powered database client and MCP server for desktop and web_
> L41: - MCP server. Claude Code, Cursor and other agents can query your databases. Every write waits for your click.

## 星数曲线

```mermaid
xychart-beta
    title "wannabespace/tamery 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-26", "2026-11-30"]
    y-axis "stars" 1457 --> 1474
    line [1460, 1461, 1463, 1458, 1469, 1468, 1469, 1470, 1471, 1473, 1473]
```

2026-10-28 1,460 → 2026-11-30 1,473（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `f0033f53851f` · [字段定义](../../DATASET.md)*
