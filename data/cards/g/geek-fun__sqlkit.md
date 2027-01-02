# geek-fun/sqlkit

⭐ 221 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/geek-fun/sqlkit) · [官网](https://www.geekfun.club/products/sqlkit/) · 组织维护

**面向开发者的跨平台桌面 SQL 客户端，内置 AI 助手与 MCP 服务器**

GEEKFUN 开源的桌面数据库客户端，支持 68 种连接配置，覆盖 PostgreSQL、MySQL、Oracle、SQL Server、SQLite、ClickHouse、DuckDB 等数据库，提供表浏览、查询计划查看、结果导出、跨引擎数据迁移与 SSH 隧道等功能。基于 Rust 与 Tauri v2，内置驱动无需 Java，JDBC 配置可按需安装 Java 运行时与驱动。AI 部分：自然语言生成 SQL、慢查询优化、错误修复，支持 OpenAI/Anthropic/DeepSeek/Ollama 自带密钥；MCP 桥接可将连接暴露给 Codex、Claude Code 等代理。高级功能（AI、MCP、ER 图等）需付费订阅。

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

- 68 种数据库连接配置，Rust 原生驱动加 JDBC/HTTP 桥接分层支持
- AI 查询生成、SQL 优化与错误修复，支持 OpenAI、Anthropic、DeepSeek、Ollama 自带密钥
- MCP 服务器通过本地 HTTP 桥接（127.0.0.1）向 AI 代理暴露连接，带分级权限与 AST 查询分类
- Monaco 编辑器、SSH 隧道、OS 钥匙链加密存储、跨引擎数据传输

## 适用场景

- 用统一 GUI 管理多种数据库的连接、表结构与查询
- 用自然语言生成并优化 SQL，自动修复查询错误
- 通过 MCP 让 Codex、Claude Code、Cursor 等 AI 代理访问受控的数据库连接
- 在 PostgreSQL、ClickHouse、MySQL 等引擎间做免中间文件的批量数据迁移

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **SqlKit is GEEKFUN’s open-source desktop SQL client for macOS, Windows and Linux.** Browse tables, inspect query pl
> L54: Describe what you need in natural language — the agent reads your schema, writes queries, optimizes slow SQL, expla
> L239: Yes — the **Community edition** is free and open source under the Apache 2.0 license. Connections, SQL editing, sc

## 星数曲线

```mermaid
xychart-beta
    title "geek-fun/sqlkit 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 211 --> 326
    line [312, 314, 315, 317, 258, 257, 224, 220, 221, 221]
```

2026-12-04 312 → 2027-01-02 221（-91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `112b3bfbdfe0` · [字段定义](../../DATASET.md)*
