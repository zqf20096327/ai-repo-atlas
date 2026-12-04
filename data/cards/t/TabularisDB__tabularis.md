# TabularisDB/tabularis

⭐ 5,603 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护 · 中文 README

**开源桌面 SQL 工作台：连接多数据库并内建 MCP 服务 AI 代理调用**

基于 Tauri/Electron 之外的桌面 SQL 工作台，内置 PostgreSQL、MySQL/MariaDB、SQLite 三种驱动，另通过 JSON-RPC over stdio 插件系统支持 30 个驱动插件（ClickHouse、DuckDB、MongoDB、Redis、Oracle 等）。功能含 SQL 笔记本（SQL+Markdown 单元格、跨单元格变量与图表）、可视化 EXPLAIN 执行计划图、ER 图、拖拽式查询构建器与数据网格编辑。内建 MCP 服务器让 Claude、Cursor、Devin 等代理读取 schema 并在本应用内执行查询；AI text-to-SQL 可配合本地模型 Ollama。提供 WinGet/Homebrew/Snap/Flatpak/AppImage/AUR 等安装方式。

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

- 内建 MCP 服务器，供 Claude、Cursor、Devin 读取 schema 并执行查询
- 3 个内置驱动 + 30 个驱动插件，插件可用任意语言编写（JSON-RPC over stdio）
- SQL 笔记本：SQL+Markdown 单元格、跨单元格变量、图表导出
- 可视化 EXPLAIN 执行计划图与拖拽式查询构建器

## 适用场景

- 用统一桌面客户端管理 MySQL、PostgreSQL、SQLite 及插件扩展的多种数据库
- 让 AI 代理（Claude/Cursor/Devin）通过 MCP 直接查询我的数据库
- 在 SQL 笔记本中组合查询、参数与图表做数据分析
- 可视化查看并优化慢查询执行计划

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: Tabularis is an open-source desktop SQL workspace with 3 built-in database drivers and 30 shipped driver plugins, in
> L73: |AI text-to-SQL with **local models** (Ollama)|✅|Cloud-based AI assistant|❌|❌|
> L290: Tabularis is **hackable with an external plugin system**. Plugins are standalone executables that communicate with

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5244 --> 5635
    line [5347, 5353, 5276, 5406, 5443, 5454, 5462, 5466, 5470, 5475, 5482, 5491, 5497, 5507, 5513, 5518, 5521, 5531, 5543, 5547, 5555, 5557, 5568, 5582, 5596, 5603]
```

2026-11-01 5,347 → 2026-12-04 5,603（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `c011ff73ac85` · [字段定义](../../DATASET.md)*
