# remcostoeten/dora

⭐ 20 · TypeScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/remcostoeten/dora) · [官网](https://doradb.app) · 个人维护

**开源桌面数据库客户端，支持多引擎浏览、SQL 与 AI 生成**

基于 Rust 与 Tauri 的原生桌面数据库工作台，支持 PostgreSQL、MySQL、MariaDB、CockroachDB、SQL Server、SQLite、libSQL/Turso、Cloudflare D1、DuckDB、Redis/Valkey 及 CSV/JSON/Parquet 文件查询。提供表格内联编辑（含 dry-run）、Monaco 多标签 SQL 控制台、Drizzle/Prisma 查询与 schema 对比。AI SQL 生成通过 OpenAI、Anthropic、Gemini 等多家服务商或本地 Ollama 实现，未配置 API key 时 AI 功能不启用。另内置本地 MCP server 供 Claude Code、Cursor 等编码代理按权限访问连接。提供 macOS/Windows/Linux 多渠道安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 11 类引擎的数据浏览、内联编辑与 SQL 查询
- schema 级 AI SQL 生成，可选本地离线 Ollama
- 内置 MCP server，按连接授予读/提议/读写权限
- 托管账号 OAuth/token 登录替代手填连接串

## 适用场景

- 统一管理多种数据库的日常浏览与数据编辑
- 用 AI 依据表结构生成 SQL 再人工确认执行
- 让 Claude Code/Cursor 通过 MCP 安全访问数据库连接
- 把 CSV/JSON/Parquet 文件当作表来查询与跨文件 join

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A native desktop database workbench for PostgreSQL, MySQL, MariaDB, CockroachDB, SQL Server,
> L35: - **Schema-grounded AI SQL** on `⌘I` / `Ctrl+I`, through OpenAI, Anthropic, Gemini, Groq, DeepSeek, Kimi, GLM, Qwen
> L40: - Built-in local **MCP server** (`dora --mcp-stdio`) so coding agents like Claude Code and Cursor reach only the co

## 星数曲线

```mermaid
xychart-beta
    title "remcostoeten/dora 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-05", "2026-12-16", "2026-12-27"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-28 17 → 2026-12-27 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dedb5374ac58` · [字段定义](../../DATASET.md)*
