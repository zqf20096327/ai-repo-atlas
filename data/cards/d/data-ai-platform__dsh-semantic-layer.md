# data-ai-platform/dsh-semantic-layer

⭐ 3 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/data-ai-platform/dsh-semantic-layer) · [官网](https://data-ai-platform.github.io/dsh-semantic-layer/) · 组织维护 · 中文 README

**DeepSeek Harness 的语义层插件：自然语言问数与指标管理**

DSH Web 端插件，将指标定义、表关系与业务规则存入本地语义库；在对话中选择语义库后，Agent 先查库中的定义，再编写并运行只读 SQL。支持导入本地 CSV/Excel（生成只读 SQLite 快照）、19 种数据库连接（SQLite/MySQL/PostgreSQL/ClickHouse/Snowflake/BigQuery/Athena 等），默认结果上限 100 行（可调至 500）。查询仅做单条 SELECT/WITH 检查，安全边界依赖数据库账户权限；指标的业务定义由用户自行确认，插件不做自动校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语义库保存指标定义与表关系，供对话 Agent 查询后生成只读 SQL
- 19 种数据库连接（13 直连 + 6 模板）与 CSV/Excel 本地导入
- 只读约束：单条 SELECT/WITH 检查、只读账户与只读 SQLite 快照
- 内置 Northwind 示例库（离线只读 SQLite，无需数据库账号）

## 适用场景

- 统一 new user 等指标口径后用自然语言问数
- 连接现有业务库做只读取数与分渠道拆解分析
- 导入本地 CSV/Excel 文件在对话中查询
- 把 MySQL/PostgreSQL/Snowflake 等多源数据接入 ChatBI 流程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Ask questions about your data in DeepSeek Harness. Save metric definitions, table relationships, and business rules 
> L15: ## Installation
> L41: 3. Under **Knowledge → Metrics**, record the definition and calculation, including filters and deduplication rules.

## 星数曲线

```mermaid
xychart-beta
    title "data-ai-platform/dsh-semantic-layer 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `edd71f68c469` · [字段定义](../../DATASET.md)*
