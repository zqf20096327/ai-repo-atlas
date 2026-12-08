# MaloneTalk/DataAgent

⭐ 82 · Java · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/MaloneTalk/DataAgent) · 个人维护 · 中文 README

**面向业务人员的中文自然语言查数与数据分析智能体**

Java 后端 + Vue3 前端的数据分析智能体：用户以中文提问，系统经 LLM ReAct 工具调用将问题转为 SQL 在目标库执行，并对查询结果自动运行 Python 统计分析（相关性、回归、分布检验），以 SSE 流式对话返回。核心机制是语义层：以'域'组织表，由 LLM 推理选表而非向量召回。基于 JDBC 抽象接入多种数据库，提供角色权限、表列授权、图表生成、CSV 导入、OTel 可观测性，并可通过 CLI 与 Skill 目录接入外部 Agent。快速启动需 JDK 17+、Maven、Node.js 22 与 MySQL 8。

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

- 语义层由 LLM 推理域与选表，不使用向量检索，无需维护 embedding 索引
- JDBC 标准接口覆盖 MySQL / PostgreSQL / Oracle / ClickHouse / SQL Server / 达梦 / OceanBase / SQLite
- 查询结果自动执行 Python 统计分析并生成交互图表
- 提供 data-agent-cli 与可复制到 Claude Code、Cursor 等目录的问数 Skill

## 适用场景

- 业务人员用中文直接查询数据库获取统计结果与图表
- 企业内网部署按角色与表白名单管控数据访问
- 让 Claude Code / Cursor 等外部 Agent 通过只读工具接入企业数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Data Agent** 是一个面向业务人员的自然语言数据分析智能体：你用中文提问，它把问题理解成 SQL 或 Python 分析代码、执行查询与统计计算，并以流式对话的方式把结果与分析返回给你。它内置**语义层**，把"业务语
> L18: - **自然语言查数**：基于 LLM + ReAct 工具调用，把自然语言转为 SQL 并在目标库执行，全程流式输出。
> L25: - **语义层（无向量召回）**：以"域（Domain）"组织表，由 LLM 在工具调用时**推理出业务问题所属域、主动选表**，而非向量相似度召回——更精准、更稳定，也无需维护任何 embedding 索引。维度包括领域描述、逻

## 星数曲线

```mermaid
xychart-beta
    title "MaloneTalk/DataAgent 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-16", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-08"]
    y-axis "stars" 76 --> 83
    line [77, 78, 79, 80, 81, 82, 82]
```

2026-11-08 77 → 2026-12-08 82（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bcb776876e43` · [字段定义](../../DATASET.md)*
