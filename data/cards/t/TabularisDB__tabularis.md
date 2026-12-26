# TabularisDB/tabularis

⭐ 5,842 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护 · 中文 README

**支持 MCP 接入 AI agent 的开源 SQL 工作台（桌面端）**

开源桌面 SQL 工作台，内置 MySQL/MariaDB、SQLite、PostgreSQL 驱动，另有 30+ 数据库驱动通过插件（JSON-RPC over stdio，任意语言）安装。功能含连接管理（SSH 隧道、Docker 容器目标、Keychain 存密）、ER 图、Monaco 编辑器、SQL Notebook（跨单元格变量、图表、参数）、可视化查询构建器与 Visual EXPLAIN。内置 MCP 服务器让 AI agent 浏览 schema 与执行查询，写操作默认需批准；text-to-SQL 支持本地模型（Ollama）。提供 WinGet/brew/snap/Flatpak/AUR/AppImage 等多平台安装。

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

- 内置 MCP 服务器，AI agent 可读 schema 与执行查询，写操作默认需批准
- 任意语言插件驱动体系（JSON-RPC over stdio），30+ 附加数据库驱动
- SQL Notebook：SQL+Markdown 单元格、跨单元格变量、参数与图表
- 支持本地模型（Ollama）的 text-to-SQL

## 适用场景

- 一站式管理 MySQL/PostgreSQL/SQLite 连接、编辑与导出数据
- 通过 MCP 让 Claude Code、Cursor 等 agent 查询数据库
- 用 Notebook 组织带参数与图表的 SQL 分析
- 无网/本地环境下用 Ollama 做 text-to-SQL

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5518 --> 5871
    line [5547, 5555, 5557, 5568, 5582, 5596, 5603, 5615, 5618, 5622, 5629, 5643, 5649, 5657, 5682, 5731, 5764, 5770, 5788, 5800, 5809, 5813, 5822, 5827, 5833, 5837, 5842]
```

2026-11-27 5,547 → 2026-12-26 5,842（+295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8fcd3e24202e` · [字段定义](../../DATASET.md)*
