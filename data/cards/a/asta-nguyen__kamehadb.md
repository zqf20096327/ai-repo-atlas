# asta-nguyen/kamehadb

⭐ 14 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/asta-nguyen/kamehadb) · [官网](https://kamehadb.astalife.co) · 个人维护

**本地优先的跨平台数据库桌面客户端，可用自然语言对话生成查询**

基于 Wails（Go 后端 + React 前端）的桌面数据库工作台，支持 PostgreSQL、MySQL、MariaDB、SQLite、SQL Server、Oracle、ClickHouse、DuckDB、MongoDB、Redis 共 10 种引擎的连接、模式浏览、查询、图表与历史记录。AI 部分：多供应商聊天（Ollama 本地/云、OpenAI、9Router、DeepSeek、Gemini）读取实际 DDL、索引与约束后生成 SQL、MongoDB pipeline 与 Redis 命令，生成结果仅展示待确认、不自动执行；另提供只读 MCP 服务器供 Codex/Claude Code 等客户端查询 schema。元数据存本地 SQLite，无遥测。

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

- 10 种数据库引擎在同一桌面应用中管理
- 多供应商 AI 聊天读取真实 schema 上下文生成 SQL/Mongo pipeline/Redis 命令
- 生成 SQL 仅展示待审，不经聊天流程执行
- 内置只读 MCP 服务器（loopback + bearer token）供本地 AI 客户端调用

## 适用场景

- 在一个客户端里跨多种数据库浏览 schema 和执行查询
- 用自然语言对话生成 SQL 并人工确认后使用
- 让 Codex/Claude Code 等客户端通过 MCP 只读检查数据库 schema
- 捕获 schema 快照并自动生成迁移 DDL

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **KamehaDB** is a local-first, cross-platform desktop database workspace that connects to PostgreSQL, MySQL, MariaDB
> L14: - **AI with real schema context** — multi-provider chat (OpenAI, Ollama local + cloud, 9Router, DeepSeek, Gemini) r

## 星数曲线

```mermaid
xychart-beta
    title "asta-nguyen/kamehadb 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `801acf92af5f` · [字段定义](../../DATASET.md)*
