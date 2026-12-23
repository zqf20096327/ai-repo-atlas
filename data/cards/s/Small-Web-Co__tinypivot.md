# Small-Web-Co/tinypivot

⭐ 21 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Small-Web-Co/tinypivot) · [官网](https://tiny-pivot.com) · 组织维护

**AI Agent 交互式数据分析 IDE（MCP）+ React/Vue 3 数据表格库**

同一引擎的三种用法：①React/Vue 3 组件库提供类 Excel 的 DataGrid、透视表、图表与导出；②内嵌 BYOK AI Data Analyst，用用户自己的 OpenAI/Anthropic key 做 SQL 自然语言查询；③tinypivot-mcp 让 AI Agent 通过 MCP 加载文件、执行 SQL、生成图表与透视表，过程在本地 TinyPivot Studio 展示每步 SQL，行数据留在本地不计入模型上下文。免费层含无限本地行与数仓直连，Pro 为一次性/订阅付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 包一条命令自动配置 Claude Code、Cursor、Codex CLI 等多个 AI 宿主
- 本地流式传输行数据，仅向 LLM 发送摘要，Token 节省且本地交互 $0
- 免费直连 BigQuery、Snowflake、Databricks、ClickHouse、MySQL、PostgreSQL 只读查询
- React/Vue 3 组件支持透视表、CSV 导出等免费功能与 Excel 导出等 Pro 功能

## 适用场景

- 让 Claude Code 等 AI Agent 交互式分析 CSV/Parquet/数仓数据
- 在 React/Vue 应用中嵌入数据表格与透视表
- 用自有 API key 在应用内实现自然语言查询数据
- 终端中生成 Unicode 图表与 TUI 查看分析过程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L17: ### One Engine, Three Ways to Use TinyPivot
> L32: ## In-Agent Analytics (TinyPivot MCP App & Claude Plugin)
> L23: |**AI Users & Data Analysts**|`@smallwebco/tinypivot-mcp`|Interactive Charts, Pivot Tables, Terminal Cards, Live Gh

## 星数曲线

```mermaid
xychart-beta
    title "Small-Web-Co/tinypivot 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-07", "2026-12-13", "2026-12-23"]
    y-axis "stars" 12 --> 22
    line [13, 17, 18, 19, 20, 21, 21]
```

2026-11-24 13 → 2026-12-23 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6ad45af2ca89` · [字段定义](../../DATASET.md)*
