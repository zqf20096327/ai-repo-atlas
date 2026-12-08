# TabularisDB/tabularis

⭐ 5,622 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护

**开源桌面 SQL 工作台，内置 MCP 服务器供 AI agent 读库查询**

面向开发者与数据库使用者的桌面 SQL 工作台，内置 PostgreSQL、MySQL/MariaDB、SQLite 三个驱动，其余数据库通过 JSON-RPC 2.0 over stdio 的插件接入，官方提供 30 个驱动插件（SQL Server、DuckDB、ClickHouse、Redis、MongoDB 等）。功能包括 SQL 编辑器、SQL+Markdown 单元格的 SQL Notebooks、ER 图、可视化查询构建器、可视化 EXPLAIN、数据网格编辑与多格式导出。内置 MCP 服务器，使 Claude、Cursor、Devin 等 agent 可读取 schema 并执行查询；另支持基于 Ollama 本地模型的 text-to-SQL 与编辑器内 AI 辅助。提供 WinGet/brew/snap/Flatpak/AUR 等多平台安装方式。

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

- 内置 MCP 服务器，Claude/Cursor/Devin 可读取 schema 并执行查询
- 3 个内置驱动 + 30 个 JSON-RPC 插件驱动的多数据库接入
- SQL Notebooks：SQL+Markdown 单元格、跨单元格变量与图表
- 插件可用任意语言编写，通过插件注册表免重启安装

## 适用场景

- 用一个桌面客户端管理 MySQL、PostgreSQL、SQLite 及插件扩展的多种数据库
- 让 AI agent 通过 MCP 直接查询和浏览我的数据库 schema
- 在 Notebooks 里混排 SQL 与 Markdown 并生成图表做数据分析
- 用可视化查询构建器和 ER 图替代手写复杂 JOIN

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: Tabularis is an open-source desktop SQL workspace with 3 built-in database drivers and 30 shipped driver plugins, in
> L71: |Built-in MCP server for AI agents|✅|❌|❌|❌|
> L73: |AI text-to-SQL with **local models** (Ollama)|✅|Cloud-based AI assistant|❌|❌|

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5385 --> 5643
    line [5406, 5443, 5454, 5462, 5466, 5470, 5475, 5482, 5491, 5497, 5507, 5513, 5518, 5521, 5531, 5543, 5547, 5555, 5557, 5568, 5582, 5596, 5603, 5615, 5618, 5622, 5622]
```

2026-11-08 5,406 → 2026-12-08 5,622（+216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `49bf9d0ea5b5` · [字段定义](../../DATASET.md)*
