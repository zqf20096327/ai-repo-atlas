# MaloneTalk/DataAgent

⭐ 87 · Java · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/MaloneTalk/DataAgent) · 个人维护 · 中文 README

**面向业务人员的中文自然语言查数与分析智能体**

基于 LLM + ReAct 工具调用的数据分析智能体：用户以中文提问，系统将问题转换为 SQL 执行查询，并用 Python 完成相关性、回归、分布检验等统计计算，以 SSE 流式对话返回结果。核心机制是以

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言转 SQL 执行，配合 Python 统计分析（相关性/回归/分布检验）
- 语义层用 LLM 推理选域选表，不依赖向量召回与 embedding 索引
- 基于 JDBC 标准接入 8 种数据库，支持同一会话多数据源
- 对外提供 REST 工具接口、npm CLI 与可复制到 Skill 目录的问数 Skill

## 适用场景

- 业务人员用中文直接查询数据库并生成图表
- 在企业内为多个 JDBC 数据源统一提供受权限管控的问数入口
- 把问数能力以 Skill/工具形式接入 Claude Code、Cursor 等外部 Agent
- 导出带 SQL、指标、表列来源的数据证据与报表

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Data Agent** 是一个面向业务人员的自然语言数据分析智能体：你用中文提问，它把问题理解成 SQL 或 Python 分析代码、执行查询与统计计算，并以流式对话的方式把结果与分析返回给你。它内置**语义层**，把"业务语
> L18: - **自然语言查数**：基于 LLM + ReAct 工具调用，把自然语言转为 SQL 并在目标库执行，全程流式输出。
> L21: - **多数据源（JDBC 抽象）**：连接与元数据读取基于 JDBC 标准 API，内置类型覆盖 MySQL / PostgreSQL / Oracle / ClickHouse / SQL Server / 达梦 / Ocea

## 星数曲线

```mermaid
xychart-beta
    title "MaloneTalk/DataAgent 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 77 --> 88
    line [78, 79, 80, 81, 82, 85, 87]
```

2026-11-13 78 → 2026-12-12 87（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5a5f87f262b1` · [字段定义](../../DATASET.md)*
