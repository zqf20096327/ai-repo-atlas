# dixi-labs/dixi

⭐ 47 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/dixi-labs/dixi) · [官网](https://usedixi.com) · 个人维护

**自托管发布层：发布 AI 生成的 HTML 报告并按行控权**

Dixi 是开源自托管的数据报告发布层：用户描述报表需求、由连接的 AI 通过 MCP 生成草稿，人工审核后发布为纯文本 HTML 报告；服务端按计划自动刷新查询，并在页面发送前做行级权限过滤，使同一链接对不同读者显示不同数据。支持从 Power BI/Tableau/Looker/Excel 迁移报表、从 dbt manifest 导入指标、Slack/Teams/Telegram 告警及 Python 客户端读取数据。限制：单服务器单容器、无集群，运行需 Docker 与 Compose v2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 经 MCP 生成报告草稿，人工审核后发布并对比新旧数字
- 服务端行级权限：页面发送前移除无权行
- 定时自动执行 SQL 刷新，读取 BigQuery/Snowflake/PostgreSQL/MySQL 等 9 类数据源
- 报告为文本（spec.json、SQL、HTML），可逐版本读取与恢复

## 适用场景

- 让团队通过 AI 起草并发布带权限控制的数据报告
- 同一报表链接按读者身份展示各自的数据行
- 为数据分析师提供与报表同权限的 Notebook 数据接口
- 把 Power BI/Tableau 报表连同数字对比迁移过来

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L49: **AI proposes, a person publishes.** Connect Claude, ChatGPT or any MCP client, or paste a brief into any chat. A r
> L54: **One link that stays up to date.** Dixi runs the queries on a schedule, without the AI. It reads BigQuery, Databri
> L94:   AI["Claude, ChatGPT,<br>your notebook"] -->|"draft over MCP"| R{"A person<br>publishes"}

## 星数曲线

```mermaid
xychart-beta
    title "dixi-labs/dixi 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 51
    line [4, 19, 32, 47]
```

2026-12-27 4 → 2027-01-01 47（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c563404df16b` · [字段定义](../../DATASET.md)*
