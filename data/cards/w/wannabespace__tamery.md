# wannabespace/tamery

⭐ 1,474 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/wannabespace/tamery) · [官网](https://tamery.app) · 组织维护

**面向开发者与其 AI 代理的数据库客户端（桌面/Web）**

Tamery 是一个数据库客户端，提供桌面与 Web 两种形态，支持 PostgreSQL、TimescaleDB、MySQL、MariaDB、SQL Server、Oracle、ClickHouse、MongoDB、SQLite、DuckDB 等数据源。核心功能包括表格浏览与单元格编辑、带 schema 自动补全的查询编辑器、schema 可视化、跨设备连接同步、SSH 隧道与 SSL。AI 相关机制：内置 SQL 写作/解释/修复助手（写操作需批准或经检查）；同时运行 MCP server，使 Claude Code、Cursor 等代理可按连接级权限（只读/写入前确认等）查询数据库。日常功能免费，完整 AI 助手属 Pro 版；仓库不接受 PR，仅接受 issue。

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

- AI 助手生成/解释/修复 SQL，写操作需用户批准或 Auto 模式经检查
- 内置 MCP server，代理可经连接级权限策略访问数据库
- 支持粘贴连接字符串/.env/JDBC URL/psql 命令自动识别连接
- 连接字符串加密，Metadata only 模式不出本机；支持离线使用

## 适用场景

- 用一个客户端管理多种数据库的连接、浏览与查询
- 让 Claude Code/Cursor 等代理在受控权限下查询数据库
- 通过自然语言让 AI 生成并修复 SQL

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: _The AI-powered database client and MCP server for desktop and web_
> L41: - MCP server. Claude Code, Cursor and other agents can query your databases. Each connection decides: not shared, r

## 星数曲线

```mermaid
xychart-beta
    title "wannabespace/tamery 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-05"]
    y-axis "stars" 1457 --> 1476
    line [1463, 1458, 1469, 1468, 1469, 1470, 1471, 1473, 1475, 1474]
```

2026-11-02 1,463 → 2026-12-05 1,474（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `ae989e199604` · [字段定义](../../DATASET.md)*
