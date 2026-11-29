# wannabespace/tamery

⭐ 1,473 · TypeScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/wannabespace/tamery) · [官网](https://tamery.app) · 组织维护

**给开发者和 AI agent 用的桌面/网页数据库客户端**

Tamery 是一个数据库客户端与 MCP 服务器，支持 PostgreSQL、MySQL、MariaDB、SQL Server、Oracle、ClickHouse、MongoDB、SQLite、DuckDB 等多种数据库。提供表浏览、带自动补全的查询编辑器、模式可视化、SSH 隧道与加密连接同步等功能。AI 部分包括可编写、解释和修复 SQL 的 AI 助手（Pro 功能），以及允许 Claude Code、Cursor 等 agent 通过 MCP 查询数据库的 MCP 服务器，写操作需用户确认。桌面端可用 Homebrew/AUR 安装，Web 端可自托管运行。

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

- MCP server 让 Claude Code、Cursor 等 agent 查询数据库，写操作需用户点击确认
- AI 助手可编写、解释和修复 SQL（Pro 功能）
- 支持 PostgreSQL、MySQL、ClickHouse、SQLite 等 10 余种数据库连接
- 连接字符串加密，Metadata only 模式下不出本机

## 适用场景

- 在图形界面中浏览、编辑和查询多种数据库
- 让 AI agent 通过 MCP 安全地查询业务数据库
- 用 AI 助手生成和修复 SQL 语句
- 跨设备同步数据库连接配置

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: _The AI-powered database client and MCP server for desktop and web_
> L41: - MCP server. Claude Code, Cursor and other agents can query your databases. Every write waits for your click.

## 星数曲线

```mermaid
xychart-beta
    title "wannabespace/tamery 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-26", "2026-11-29"]
    y-axis "stars" 1457 --> 1474
    line [1458, 1460, 1461, 1463, 1458, 1469, 1468, 1469, 1470, 1471, 1473, 1473]
```

2026-10-27 1,458 → 2026-11-29 1,473（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `01ac2eeb1cf9` · [字段定义](../../DATASET.md)*
