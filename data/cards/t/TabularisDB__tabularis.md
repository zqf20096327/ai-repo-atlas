# TabularisDB/tabularis

⭐ 5,833 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护 · 中文 README

**面向开发者的桌面 SQL 工作台，内置 MCP 服务器供 AI 代理查库**

开源桌面 SQL 工作台，原生支持 MySQL/MariaDB、SQLite、PostgreSQL，另可通过插件接入 30+ 数据库驱动（BigQuery、ClickHouse、MongoDB、Oracle、达梦等）。功能覆盖连接管理（SSH 隧道、Docker 容器目标、系统钥匙串存密码）、ER 图、SQL 编辑器、SQL+Markdown 笔记本、可视化查询构建器与 Visual EXPLAIN。AI 机制：内置 MCP 服务器让 AI 代理浏览 schema 与执行查询（写操作默认需批准），并提供基于本地模型 Ollama 的 text-to-SQL。通过 winget/brew/snap/Flatpak/AppImage 等多渠道分发安装包。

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

- 内置 MCP 服务器，AI 代理可探索 schema 与运行查询，写操作默认需批准
- 基于本地模型 Ollama 的 AI text-to-SQL
- 30+ 数据库驱动插件，任意语言经 JSON-RPC over stdio 编写
- SQL 笔记本支持跨单元格变量、类型化参数与图表导出

## 适用场景

- 一站式管理多种数据库连接并浏览、编辑表结构
- 让 AI 代理通过 MCP 安全地查询数据库（写操作需人工批准）
- 用 SQL+Markdown 笔记本做带图表的数据分析
- 生成 ER 图和导出/导入数据库转储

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5501 --> 5863
    line [5531, 5543, 5547, 5555, 5557, 5568, 5582, 5596, 5603, 5615, 5618, 5622, 5629, 5643, 5649, 5657, 5682, 5731, 5764, 5770, 5788, 5800, 5809, 5813, 5822, 5827, 5833]
```

2026-11-25 5,531 → 2026-12-24 5,833（+302）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ba971d135912` · [字段定义](../../DATASET.md)*
