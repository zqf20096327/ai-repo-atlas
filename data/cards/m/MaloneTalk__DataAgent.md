# MaloneTalk/DataAgent

⭐ 87 · Java · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/MaloneTalk/DataAgent) · 组织维护 · 中文 README

**面向业务人员的自然语言问数智能体，中文提问生成 SQL 分析**

Data Agent 是一个自然语言数据分析智能体：用户用中文提问，系统通过 LLM + ReAct 工具调用将问题转为 SQL 或 Python 分析代码并执行，以流式对话返回结果与交互图表（ECharts）。核心机制是内置语义层，按领域组织表、列、关系与指标口径，把业务语言映射到数据表示，不使用向量索引。数据源接入基于 JDBC 抽象，覆盖 MySQL/PostgreSQL/Oracle/ClickHouse 等八种类型（默认仅内置 MySQL 驱动）。提供角色权限、表白名单、数据证据记录与 OpenTelemetry 可观测性。面向业务人员与数据团队，通过 Docker Compose 部署或经 CLI/Skill 接入外部 Agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语义层将业务语言映射到表、列、关系与指标口径，不使用向量索引
- JDBC 多数据源支持 MySQL/PostgreSQL/Oracle/ClickHouse/达梦等八种类型
- 自然语言转 SQL 与 Python 统计分析，流式输出并生成交互图表
- 支持 OpenCode、Codex、Cursor 等外部 Agent 通过 CLI 与 Skill 接入

## 适用场景

- 业务人员用中文直接查询数据库获取销售额等统计结果
- 在企业内网部署问数服务，按角色和表白名单控制数据权限
- 通过语义层统一维护指标口径，让 LLM 理解业务术语
- 将 DataAgent 作为 Skill 接入本地 Agent 进行问数操作

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Data Agent** 是一个面向业务人员的自然语言数据分析智能体：你用中文提问，它把问题理解成 SQL 或 Python 分析代码、执行查询与统计计算，并以流式对话的方式把结果与分析返回给你。它内置**语义层**，把"业务语
> L85: - **语义层**：按领域组织表、列、关系与指标口径，LLM 通过工具查找业务问题对应的数据对象。
> L78: - **自然语言查数**：基于 LLM + ReAct 工具调用，把自然语言转为 SQL 并在目标库执行；完整有界结果保存为 `result_id`，对话只展示最多 100 行预览，全程流式输出。

## 星数曲线

```mermaid
xychart-beta
    title "MaloneTalk/DataAgent 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 78 --> 88
    line [79, 80, 81, 82, 85, 87, 86, 87]
```

2026-11-19 79 → 2026-12-18 87（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bfe69ced13f6` · [字段定义](../../DATASET.md)*
