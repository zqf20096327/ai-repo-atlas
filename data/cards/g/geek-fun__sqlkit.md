# geek-fun/sqlkit

⭐ 220 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/geek-fun/sqlkit) · [官网](https://www.geekfun.club/products/sqlkit/) · 组织维护 · 中文 README

**支持 70+ 数据库的桌面 SQL 客户端，内置 AI 助手与 MCP**

GEEKFUN 开源的跨平台桌面 SQL 客户端，基于 Rust 与 Tauri v2，提供 SQL 编辑器（Monaco）、模式浏览、查询历史、结果导出、跨引擎数据迁移与 SSH 加密连接，支持 68 种连接配置。AI 部分：自然语言生成/优化 SQL 的 Agent 助手（自带 LLM key）、MCP server 可被 Claude Code/Cursor 等 agent 调用。社区版免费，AI Agent、MCP、ER 图等高级功能需付费订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 68 种连接配置，原生驱动免 Java，JDBC 桥按需安装驱动
- 自然语言生成 SQL、优化慢查询、自动修复 SQL 错误
- MCP 桥支持细粒度权限（No access/Read/Full 等）与 AST 查询分类
- 本地 HTTP 桥（127.0.0.1），凭据存于 OS keychain

## 适用场景

- 在一个桌面应用中管理多种 SQL/NoSQL 数据库连接
- 用自然语言描述需求生成并优化 SQL 查询
- 让 Claude Code/Cursor 等 agent 通过 MCP 查询数据库
- 跨数据库引擎迁移数据无需中间文件

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **SqlKit is GEEKFUN’s open-source desktop SQL client for macOS, Windows and Linux.** Browse tables, inspect query pl
> L54: Describe what you need in natural language — the agent reads your schema, writes queries, optimizes slow SQL, expla
> L63: SqlKit uses Rust and Tauri v2. The built-in PostgreSQL, MySQL, SQL Server and SQLite drivers run without Java. JDBC

## 星数曲线

```mermaid
xychart-beta
    title "geek-fun/sqlkit 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 211 --> 326
    line [308, 309, 310, 311, 312, 314, 315, 317, 258, 257, 224, 220, 220]
```

2026-11-26 308 → 2026-12-20 220（-88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f935027a586a` · [字段定义](../../DATASET.md)*
