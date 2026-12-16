# TabularisDB/tabularis

⭐ 5,764 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护

**开源跨平台 SQL 工作台，内置 MCP 服务器供 AI agent 查询数据库**

面向数据库开发者的桌面 SQL 工作台，支持 MySQL/MariaDB、SQLite、PostgreSQL，另通过插件提供 30+ 数据库驱动（BigQuery、ClickHouse、Oracle、MongoDB 等）。核心功能包括连接管理（SSH 隧道、Keychain 密码存储）、ER 图、Monaco SQL 编辑器、SQL Notebook（SQL+Markdown 单元格、跨单元格变量、图表）、可视化查询构建器、Visual EXPLAIN 与数据网格导出。AI 相关能力：内置 MCP 服务器让 AI agent 浏览 schema 并执行查询，写操作默认需人工批准；编辑器内 AI text-to-SQL 可用本地模型（Ollama）。通过 winget/brew/snap/flatpak/AUR 等多渠道分发。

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

- 内置 MCP 服务器，AI agent 可探索 schema 并运行查询，写操作默认需批准
- 支持本地模型的 AI text-to-SQL（Ollama）
- JSON-RPC over stdio 插件系统，可用任意语言编写驱动插件
- SQL Notebook：跨单元格变量、类型化参数、HTML/CSV/JSON 导出

## 适用场景

- 在图形界面管理 MySQL/PostgreSQL/SQLite 连接、浏览与编辑数据
- 让 AI agent 通过 MCP 只读探索数据库 schema 并执行查询
- 用 Notebook 混排 SQL 与 Markdown 并生成图表
- 通过 SSH 隧道安全连接远程数据库并导出 SQL Dump

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: Tabularis is an open-source SQL workspace for MySQL/MariaDB, SQLite and PostgreSQL, with 30+ additional drivers avai
> L78: |AI text-to-SQL with **local models** (Ollama)|✅|Cloud-based AI assistant|❌|❌|
> L220: - Support for **MySQL/MariaDB**, **PostgreSQL** (with multi-schema support) and **SQLite**, with multi-database se

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5454 --> 5792
    line [5482, 5491, 5497, 5507, 5513, 5518, 5521, 5531, 5543, 5547, 5555, 5557, 5568, 5582, 5596, 5603, 5615, 5618, 5622, 5629, 5643, 5649, 5657, 5682, 5731, 5764]
```

2026-11-17 5,482 → 2026-12-16 5,764（+282）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `b7f75f67b367` · [字段定义](../../DATASET.md)*
