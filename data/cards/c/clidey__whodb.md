# clidey/whodb

⭐ 5,079 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/clidey/whodb) · [官网](https://whodb.com) · 组织维护

**自托管数据库工作台：浏览、编辑、查询与 AI 问答**

基于 Go 后端与 React/TypeScript 前端的自托管数据库工作台，以浏览器为主要形态，另提供桌面应用与终端 CLI。功能包括表格网格式数据浏览编辑、交互式模式关系图、多单元格查询草稿板（带自动补全与历史）、导入导出与模拟数据生成。支持 PostgreSQL、MySQL、MongoDB、Redis、ClickHouse 等多种数据源。AI 为可选功能：可接入 Ollama、OpenAI、Anthropic、LM Studio 等，以自然语言提问。CLI 内置 MCP server 供 AI 工具调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 16+ 种数据库（关系型、文档、KV、搜索引擎、列存）
- 表格网格编辑、交互式 schema 关系图与多单元格查询草稿板
- 可选接入 Ollama/LM Studio 本地模型或托管 AI 提供商
- CLI 内置 MCP server，Docker/桌面/Snap/npm 多种安装途径

## 适用场景

- 本地数据库的日常浏览、查询与数据编辑
- 帮助同事探索不熟悉的数据库 schema
- 通过自然语言向数据库提问
- 用 MCP server 让 AI 工具连接数据库

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L38: Use it when you want to inspect a local database, help a teammate explore unfamiliar data, or work without installi
> L54: - **Browse and edit data** in a spreadsheet-style grid with sorting, filtering, pagination, and inline editing.
> L130: You can add a hosted AI provider directly from WhoDB—no backend configuration or restart is required. Open Chat, c

## 星数曲线

```mermaid
xychart-beta
    title "clidey/whodb 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 5038 --> 5082
    line [5048, 5041, 5051, 5053, 5054, 5055, 5056, 5058, 5059, 5060, 5063, 5064, 5065, 5066, 5069, 5070, 5071, 5074, 5077, 5076, 5079]
```

2026-11-02 5,048 → 2026-12-05 5,079（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4269097462d5` · [字段定义](../../DATASET.md)*
