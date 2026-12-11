# TabularisDB/tabularis

⭐ 5,643 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/TabularisDB/tabularis) · [官网](https://tabularis.dev) · 组织维护

**面向数据库使用者的开源桌面 SQL 工作台，内置 MCP 服务器供 AI 客户端读取**

跨平台桌面 SQL 工作台：内置 PostgreSQL、MySQL/MariaDB、SQLite 三种驱动，另提供 30 个可安装驱动插件（DuckDB、ClickHouse、Redis 等）。功能包括连接管理（SSH 隧道、Keychain 密码存储）、ER 图、SQL 笔记本（SQL+Markdown 单元格、跨单元格变量与图表）、可视化查询构建器与可视化 EXPLAIN。通过 JSON-RPC over stdio 的插件系统可支持任意语言的驱动。内置 MCP 服务器，使 Claude、Cursor、Devin 等客户端可读取 schema 并执行查询；支持 Ollama 本地模型的文本转 SQL。通过 WinGet/Homebrew/Snap/Flatpak/AppImage/AUR 等方式安装。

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

- 内置 MCP 服务器，供 Claude/Cursor/Devin 等客户端读取 schema 并执行查询
- 3 个内置驱动 + 30 个驱动插件，插件以 JSON-RPC over stdio 用任意语言编写
- SQL 笔记本：SQL+Markdown 单元格、跨单元格变量、参数类型化与图表
- 支持 Ollama 本地模型的文本转 SQL 与 AI 辅助编辑覆盖层

## 适用场景

- 在统一桌面客户端中管理 PostgreSQL、MySQL、SQLite 及插件数据库连接
- 让 Claude/Cursor 等 AI 客户端通过 MCP 读取数据库 schema 并执行查询
- 用 SQL 笔记本组合查询、文档与图表并导出为 HTML/CSV/JSON
- 以可视化方式构建查询并查看交互式执行计划图

## 场景标签

 · 领域:数据库工具/开发者工具

## 证据(README 行号)

> L6: Tabularis is an open-source desktop SQL workspace with 3 built-in database drivers and 30 installable driver plugins
> L71: |Built-in MCP server for AI agents|✅|❌|❌|❌|
> L290: Tabularis is **hackable with an external plugin system**. Plugins are standalone executables that communicate with

## 星数曲线

```mermaid
xychart-beta
    title "TabularisDB/tabularis 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5444 --> 5661
    line [5462, 5466, 5470, 5475, 5482, 5491, 5497, 5507, 5513, 5518, 5521, 5531, 5543, 5547, 5555, 5557, 5568, 5582, 5596, 5603, 5615, 5618, 5622, 5629, 5643, 5643]
```

2026-11-12 5,462 → 2026-12-11 5,643（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `6a4838c6addb` · [字段定义](../../DATASET.md)*
