# TabularisDB/tabularis

⭐ 5,872 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护

**开源跨平台 SQL 工作台：管理 MySQL/PostgreSQL/SQLite 并供 AI agent 查询**

开源桌面 SQL 工作台，内置支持 MySQL/MariaDB、SQLite、PostgreSQL，另可通过插件安装 30+ 数据库驱动（BigQuery、ClickHouse、MongoDB、Oracle、Redis 等）。核心功能包括连接管理（SSH 隧道、Docker 容器目标、Keychain 密码存储）、ER 图、Monaco 编辑器、SQL/Markdown 混合笔记本与图表。内置 MCP 服务器供 AI agent 探索 schema 与执行查询，写操作默认需批准；支持基于本地模型（Ollama）的 text-to-SQL。提供 winget/brew/snap/Flatpak/AUR 等多平台安装方式。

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

- 内置 MCP 服务器，AI agent 可探索 schema 与执行查询，写操作默认需批准
- 30+ 数据库驱动插件（任意语言 JSON-RPC over stdio）
- SQL + Markdown 笔记本，支持跨单元格变量与图表
- 基于本地模型 Ollama 的 text-to-SQL

## 适用场景

- 用一个桌面客户端管理多种数据库连接与查询
- 让 Claude Code 等 agent 通过 MCP 安全地查询数据库
- 用笔记本记录带图表的 SQL 分析流程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: Tabularis is an open-source SQL workspace for MySQL/MariaDB, SQLite and PostgreSQL, with 30+ additional drivers avai
> L89: |AI text-to-SQL with **local models** (Ollama)|✅|Cloud-based AI assistant|❌|❌|

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 5538 --> 5902
    line [5568, 5582, 5596, 5603, 5615, 5618, 5622, 5629, 5643, 5649, 5657, 5682, 5731, 5764, 5770, 5788, 5800, 5809, 5813, 5822, 5827, 5833, 5837, 5842, 5845, 5851, 5872]
```

2026-12-01 5,568 → 2026-12-31 5,872（+304）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d3f89f600cc5` · [字段定义](../../DATASET.md)*
