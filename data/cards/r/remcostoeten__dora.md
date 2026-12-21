# remcostoeten/dora

⭐ 20 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/remcostoeten/dora) · [官网](https://doradb.app) · 个人维护

**面向开发者的开源多数据库桌面客户端，含 AI SQL 生成**

基于 Rust 与 Tauri 的桌面数据库工作台，支持 PostgreSQL、MySQL、MariaDB、CockroachDB、SQLite、libSQL/Turso、Cloudflare D1、DuckDB、Redis/Valkey 及 CSV/JSON/Parquet 文件。提供表格浏览与内联编辑（含 dry-run 暂存）、Monaco 多标签 SQL 控制台、Drizzle/Prisma 查询编写与 schema 比对。AI SQL 生成基于表 schema，可接入 OpenAI、Anthropic、Gemini、DeepSeek、Ollama 等多个提供商；内置本地 MCP server 供 Claude Code、Cursor 等编码代理访问已授权连接。安装方式覆盖 Homebrew、winget、APT、DNF、Flatpak、Snap、Nix。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 11 类数据库引擎，分 Core/Supported/Beta 三级支持并标注已知缺口
- 通过 OAuth/Token 登录 Supabase、Neon、Turso、PlanetScale 等托管平台免粘贴连接串
- 内置本地 MCP server，编码代理按连接粒度获得只读/提议/读写权限，破坏性语句需审批
- AI SQL 生成支持多提供商，Ollama 路径完全离线

## 适用场景

- 在桌面端浏览、编辑、导出多种数据库的数据
- 托管数据库免连接串登录并自动填充引擎与 SSL 配置
- 在 Claude Code 或 Cursor 中通过 MCP 复用已授权的数据库连接
- 无网络环境下用 Ollama 生成基于 schema 的 SQL

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  A native database workbench for PostgreSQL, MySQL, MariaDB, CockroachDB, SQL Server,
> L33: - **Schema-grounded AI SQL** on `⌘I` / `Ctrl+I`, through OpenAI, Anthropic, Gemini, Groq, DeepSeek, Kimi, GLM, Qwen
> L136: Dora ships a local MCP server in the same binary. Coding agents start it over

## 星数曲线

```mermaid
xychart-beta
    title "remcostoeten/dora 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-05", "2026-12-16", "2026-12-21"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-22 17 → 2026-12-21 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3310ea9cdfc8` · [字段定义](../../DATASET.md)*
