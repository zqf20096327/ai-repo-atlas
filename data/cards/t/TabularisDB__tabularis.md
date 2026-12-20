# TabularisDB/tabularis

⭐ 5,809 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护

**桌面 SQL 工作台：管理 MySQL/PG/SQLite 并内置 MCP 供 AI agent 查库**

基于 Tauri/桌面打包的开源 SQL 工作台，支持 MySQL/MariaDB、PostgreSQL、SQLite 连接管理，另可通过插件安装 30+ 数据库驱动（BigQuery、ClickHouse、MongoDB、Oracle 等）。功能覆盖 SQL 编辑器（Monaco）、SQL+Markdown 笔记本、ER 图、可视化查询构建器、Visual EXPLAIN。AI 相关机制：内置 MCP server 供 AI agent 浏览 schema 与执行查询，写操作默认需人工批准；编辑器内提供 AI text-to-SQL，可接 Ollama 本地模型。提供 winget/brew/snap 等多渠道安装。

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

- 内置 MCP server，AI agent 可探索 schema 与执行查询，写操作默认需批准
- 支持 Ollama 本地模型的 AI text-to-SQL
- 30+ 数据库驱动插件，任意语言经 JSON-RPC over stdio 编写
- SQL 笔记本：SQL+Markdown 单元、跨单元变量、图表导出

## 适用场景

- 用 AI agent/IDE 通过 MCP 协议查询和探索数据库
- 一站式管理多种数据库连接并可视化查看 ER 图
- 用笔记本组织 SQL+Markdown 分析文档并导出
- 本地模型生成 SQL，避免数据出本地

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: Tabularis is an open-source SQL workspace for MySQL/MariaDB, SQLite and PostgreSQL, with 30+ additional drivers avai
> L88: |AI text-to-SQL with **local models** (Ollama)|✅|Cloud-based AI assistant|❌|❌|

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5484 --> 5838
    line [5513, 5518, 5521, 5531, 5543, 5547, 5555, 5557, 5568, 5582, 5596, 5603, 5615, 5618, 5622, 5629, 5643, 5649, 5657, 5682, 5731, 5764, 5770, 5788, 5800, 5809]
```

2026-11-21 5,513 → 2026-12-20 5,809（+296）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4b62837bb706` · [字段定义](../../DATASET.md)*
