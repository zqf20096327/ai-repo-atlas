# MaloneTalk/DataAgent

⭐ 89 · Java · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/MaloneTalk/DataAgent) · 个人维护 · 中文 README

**面向业务人员的中文自然语言问数智能体**

Data Agent 是一个自然语言数据分析服务：用户以中文提问，系统经 ReAct 工具调用将问题转为 SQL 或 Python 分析代码，在业务库执行并以流式对话返回结果与图表。核心机制是语义层——按领域组织表、列、关系与指标口径，把业务语言映射到数据表示，不使用向量索引。数据源基于 JDBC 抽象，内置八种数据库类型支持但默认仅含 MySQL 驱动。以 Docker Compose 部署（前端 Vue3 + 后端 + MySQL），也可通过 CLI 与 Skill 供外部 Agent 接入。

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

- 语义层将业务语言映射到表列、关系与指标口径，不依赖向量检索
- JDBC 多数据源：内置 MySQL/PostgreSQL/Oracle/ClickHouse/SQL Server/达梦/OceanBase/SQLite 类型
- 自然语言转 SQL 与 Python 统计分析，完整结果以 result_id 快照保存
- 可作为 DSH 插件或 CLI + Skill 接入 Codex/Cursor/OpenCode 等外部 Agent

## 适用场景

- 业务人员用中文直接查询数据库并生成图表
- 为多数据库环境沉淀统一的指标口径与语义管理
- 在本地 Agent 中通过 Skill 完成问数与语义维护

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Data Agent** 是一个面向业务人员的自然语言数据分析智能体：你用中文提问，它把问题理解成 SQL 或 Python 分析代码、执行查询与统计计算，并以流式对话的方式把结果与分析返回给你。它内置**语义层**，把"业务语
> L83: - **自然语言查数**：基于 LLM + ReAct 工具调用，把自然语言转为 SQL 并在目标库执行；完整有界结果保存为 `result_id`，对话只展示最多 100 行预览，全程流式输出。

## 星数曲线

```mermaid
xychart-beta
    title "MaloneTalk/DataAgent 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 78 --> 90
    line [79, 80, 81, 82, 85, 87, 86, 87, 88, 87, 89]
```

2026-11-23 79 → 2026-12-22 89（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3476351f9644` · [字段定义](../../DATASET.md)*
