# clidey/whodb

⭐ 5,083 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/clidey/whodb) · [官网](https://whodb.com) · 组织维护

**自托管数据库管理工作区，AI 可选提供自然语言问答**

WhoDB Community 是一个自托管的数据库工作区，在浏览器中运行，也提供桌面应用和终端 CLI。核心功能包括表格样式浏览编辑数据、交互式 schema 图、多单元格查询暂存板（含自动补全与历史）、数据导入导出与 mock 数据生成，支持 PostgreSQL、MySQL、SQLite、MongoDB、Redis、ClickHouse 等多种数据库。AI 功能为可选项：接入 Ollama、OpenAI、Anthropic、Gemini、LM Studio 或 OpenAI 兼容提供商后可用自然语言提问，本地默认地址为 localhost:11434（Ollama）与 localhost:1234（LM Studio）。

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

- 支持 20 种左右数据库源的连接与管理
- 交互式 schema 图与表格样式数据编辑
- CLI 内置终端 UI 与 MCP 服务器（whodb mcp serve）
- AI 提供商可在界面内直接添加，本地支持 Ollama 与 LM Studio

## 适用场景

- 在网页或终端中统一管理本地和远程数据库连接
- 通过 schema 图理解表结构与表间关系
- 接入本地 Ollama 用自然语言查询数据库
- 开发测试时导入导出数据或生成 mock 数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L36: WhoDB gives you one place to explore your databases, edit data, run queries, and understand how a schema fits toget
> L38: Use it when you want to inspect a local database, help a teammate explore unfamiliar data, or work without installi

## 星数曲线

```mermaid
xychart-beta
    title "clidey/whodb 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 5057 --> 5086
    line [5059, 5060, 5063, 5064, 5065, 5066, 5069, 5070, 5071, 5074, 5077, 5076, 5079, 5080, 5081, 5082, 5084, 5081, 5083, 5083]
```

2026-11-17 5,059 → 2026-12-16 5,083（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fc9bde0ada70` · [字段定义](../../DATASET.md)*
