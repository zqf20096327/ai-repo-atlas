# TabularisDB/tabularis

⭐ 5,827 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护

**面向开发者的桌面 SQL 工作台，内置 MCP 服务器供 AI 代理查询数据库**

开源桌面 SQL 工作台，默认支持 MySQL/MariaDB、SQLite 和 PostgreSQL，并通过插件目录提供 30+ 附加数据库驱动（BigQuery、ClickHouse、Oracle、MongoDB 等）。功能包括连接管理（SSH 隧道、Docker 容器目标）、数据库树形浏览、ER 图、Monaco 编辑器、SQL Notebook（SQL+Markdown 单元格、跨单元格变量、图表）、可视化查询构建器与 EXPLAIN 计划图。内置 MCP 服务器让 AI 代理浏览 schema 并执行查询，写操作默认需审批；AI text-to-SQL 支持本地模型（Ollama）。提供多平台安装包与多语言 UI。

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

- 内置 MCP 服务器，AI 代理可探索 schema 并执行查询，写操作默认需审批
- 30+ 数据库驱动插件（JSON-RPC over stdio，任意语言编写）
- SQL Notebook：SQL/Markdown 混合单元格、跨单元格变量、内联图表
- AI text-to-SQL 支持本地模型（Ollama）

## 适用场景

- 在统一桌面界面管理多种数据库连接与查询
- 让 AI 代理以只读为主的方式探索数据库 schema 和运行查询
- 用 Notebook 组合 SQL 与 Markdown 做数据分析文档
- 通过 SSH 隧道或 Docker 容器连接远程/本地数据库

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: Tabularis is an open-source SQL workspace for MySQL/MariaDB, SQLite and PostgreSQL, with 30+ additional drivers avai
> L86: |Built-in MCP server for AI agents|✅|❌|❌|❌|
> L88: |AI text-to-SQL with **local models** (Ollama)|✅|Cloud-based AI assistant|❌|❌|

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5491 --> 5857
    line [5521, 5531, 5543, 5547, 5555, 5557, 5568, 5582, 5596, 5603, 5615, 5618, 5622, 5629, 5643, 5649, 5657, 5682, 5731, 5764, 5770, 5788, 5800, 5809, 5813, 5822, 5827]
```

2026-11-24 5,521 → 2026-12-23 5,827（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `932732582153` · [字段定义](../../DATASET.md)*
