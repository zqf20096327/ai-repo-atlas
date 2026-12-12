# TabularisDB/tabularis

⭐ 5,649 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护

**给开发者的桌面 SQL 工作台，内置 MCP 服务器供 AI 代理读库**

桌面 SQL 工作台，内置 PostgreSQL、MySQL/MariaDB、SQLite 三种驱动，另提供 30 个可安装驱动插件（DuckDB、ClickHouse、Redis、SQL Server 等）。功能包括 SQL 编辑器（Monaco）、SQL 笔记本、ER 图、可视化查询构建器、可视化 EXPLAIN 与数据网格。内置 MCP 服务器，使 Claude、Cursor、Devin 可读取模式并执行查询；支持通过本地模型 Ollama 做 AI text-to-SQL。跨平台分发：winget、Homebrew、Snap、Flatpak、AppImage、AUR、eopkg 及安装包。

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

- 内置 MCP 服务器，Claude/Cursor/Devin 可读模式并执行查询
- AI text-to-SQL 支持本地模型（Ollama）
- 30 个可安装驱动插件，插件以 JSON-RPC 2.0 over stdio 用任意语言编写
- SQL 笔记本（SQL+Markdown 单元格、跨单元格变量、图表）与可视化 EXPLAIN

## 适用场景

- 在一个桌面应用里连接多种数据库并编写、执行 SQL
- 让 AI 代理通过 MCP 读取表结构并代为查询
- 用 SQL 笔记本组织带图表和参数的分析文档
- 通过可视化查询构建器和 EXPLAIN 图排查慢查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: Tabularis is an open-source desktop SQL workspace with 3 built-in database drivers and 30 installable driver plugins
> L215: - Support for **MySQL/MariaDB**, **PostgreSQL** (with multi-schema support) and **SQLite**, with multi-database se
> L290: Tabularis is **hackable with an external plugin system**. Plugins are standalone executables that communicate with

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5448 --> 5667
    line [5466, 5470, 5475, 5482, 5491, 5497, 5507, 5513, 5518, 5521, 5531, 5543, 5547, 5555, 5557, 5568, 5582, 5596, 5603, 5615, 5618, 5622, 5629, 5643, 5649]
```

2026-11-13 5,466 → 2026-12-12 5,649（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `4c0bb21c3759` · [字段定义](../../DATASET.md)*
