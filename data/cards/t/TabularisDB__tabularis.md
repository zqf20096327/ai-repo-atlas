# TabularisDB/tabularis

⭐ 5,878 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护

**开源桌面 SQL 工作台：管理 MySQL/PG/SQLite 并内置 MCP 供 AI 查询**

桌面端 SQL 工作台，内置支持 MySQL/MariaDB、PostgreSQL、SQLite，另有 30+ 数据库驱动插件（BigQuery、ClickHouse、Oracle、MongoDB、Redis 等）可从插件目录安装。功能覆盖连接管理（SSH 隧道、Docker 容器定位）、树形数据库浏览器、ER 图、Monaco SQL 编辑器与 SQL+Markdown 笔记本。内置 MCP server 让 AI agent 浏览 schema 与执行查询，写操作默认需审批；支持 Ollama 本地模型的 text-to-SQL。通过 winget/brew/snap/Flatpak/AppImage 等多渠道分发。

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

- 内置 MCP server，AI agent 可探索 schema 与执行查询，写操作默认需审批
- 30+ 数据库驱动插件，任意语言经 JSON-RPC over stdio 编写
- SQL 笔记本：SQL+Markdown 混排、跨单元格变量、图表与 HTML/CSV/JSON 导出
- 支持 Ollama 本地模型的 AI text-to-SQL

## 适用场景

- 跨多种数据库的日常 SQL 开发与数据浏览
- 让 AI agent 受控地只读查询数据库
- 用笔记本组合 SQL、文档与图表做数据分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: Tabularis is an open-source SQL workspace for MySQL/MariaDB, SQLite and PostgreSQL, with 30+ additional drivers avai
> L89: |AI text-to-SQL with **local models** (Ollama)|✅|Cloud-based AI assistant|❌|❌|
> L132: Tabularium also publishes 7 themes, Neon for cloud database management and Google Gemini as an AI assistant.

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5568 --> 5906
    line [5596, 5603, 5615, 5618, 5622, 5629, 5643, 5649, 5657, 5682, 5731, 5764, 5770, 5788, 5800, 5809, 5813, 5822, 5827, 5833, 5837, 5842, 5845, 5851, 5872, 5878, 5878]
```

2026-12-03 5,596 → 2027-01-02 5,878（+282）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `b593019a7923` · [字段定义](../../DATASET.md)*
