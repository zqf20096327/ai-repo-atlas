# clidey/whodb

⭐ 5,084 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/clidey/whodb) · [官网](https://whodb.com) · 组织维护

**自托管数据库工作台：浏览、编辑、查询并支持自然语言问答**

WhoDB Community 是一个轻量级自托管数据库工作区，运行于浏览器，另提供桌面应用与终端 CLI。功能包括表格风格的数据浏览与内联编辑、交互式 schema 关系图、多格查询暂存板（自动补全与历史）、导入导出与 mock 数据生成。AI 聊天为可选功能：可接入 Ollama、LM Studio 等本地模型或 OpenAI、Anthropic、Gemini 等托管 provider，用自然语言提问。支持约 19 种数据库，社区版为 Apache-2.0 许可。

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

- 支持 PostgreSQL、MySQL、MongoDB、Redis、ClickHouse、Elasticsearch 等 19 种数据源
- 可选 AI provider：本地（Ollama/LM Studio）与托管（OpenAI/Anthropic/Gemini/OpenAI 兼容）
- 内置 MCP 服务器，CLI 提供 `whodb mcp serve` 命令供 AI 工具接入
- 提供 Docker、桌面应用（macOS/Windows/Snap）与 npm CLI 多种分发方式

## 适用场景

- 在一个界面里浏览、编辑和查询多种数据库
- 通过交互式关系图理解表之间的 schema 结构
- 用自然语言向数据库提问（本地或托管 AI provider）
- 通过 CLI 与 MCP server 在终端操作数据库并供 AI 工具调用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L36: WhoDB gives you one place to explore your databases, edit data, run queries, and understand how a schema fits toget
> L38: Use it when you want to inspect a local database, help a teammate explore unfamiliar data, or work without installi
> L60: - **Ask questions in plain English** using a local or hosted AI provider that you choose.

## 星数曲线

```mermaid
xychart-beta
    title "clidey/whodb 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 5061 --> 5086
    line [5063, 5064, 5065, 5066, 5069, 5070, 5071, 5074, 5077, 5076, 5079, 5080, 5081, 5082, 5084, 5081, 5083, 5084]
```

2026-11-19 5,063 → 2026-12-18 5,084（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0e332745a02b` · [字段定义](../../DATASET.md)*
