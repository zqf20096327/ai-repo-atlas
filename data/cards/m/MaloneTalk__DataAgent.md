# MaloneTalk/DataAgent

⭐ 87 · Java · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/MaloneTalk/DataAgent) · 组织维护 · 中文 README

**面向业务人员的中文自然语言数据分析智能体**

用户用中文提问，系统将问题转为 SQL 或 Python 分析代码，在 JDBC 接入的业务库上执行查询与统计计算，以流式对话返回结果与图表。内置语义层按领域组织表、列、关系与指标口径，使 LLM 将业务语言映射到数据表示，不使用向量索引。支持 MySQL/PostgreSQL/Oracle/ClickHouse 等 8 种数据库、同一会话多数据源、角色与表列级权限、OpenTelemetry 可观测性，并可通过 CLI 与 SKILL.md 接入 Codex、Cursor 等外部 Agent。Docker Compose 一键部署，前端维护模型与数据源配置。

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

- 语义层将业务语言映射到表、列、关系与指标口径，不依赖向量检索
- 基于 JDBC 抽象的多数据源支持（内置 8 种数据库类型）与同一会话多数据源查询
- 自然语言转 SQL 执行 + Python 统计分析（相关性、回归、分布检验），结果以 result_id 完整快照保存
- 通过 npm CLI 输出 SKILL.md，可接入 Codex/Cursor/OpenCode 等外部 Agent

## 适用场景

- 业务人员用中文直接查询数据库，无需写 SQL
- 对查询结果做相关性、回归等统计分析并生成图表
- 企业内按角色和表列权限管控数据访问的问数平台
- 将问数能力通过 SKILL.md 接入本地编码类 Agent

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Data Agent** 是一个面向业务人员的自然语言数据分析智能体：你用中文提问，它把问题理解成 SQL 或 Python 分析代码、执行查询与统计计算，并以流式对话的方式把结果与分析返回给你。它内置**语义层**，把"业务语
> L80: - **多模型可切换**：内置 OpenAI 兼容接口 / Ollama / 通义 DashScope / Anthropic / Gemini 等提供商，可在前端维护接入点与模型配置、测试连接并按会话选择模型，换底座模型不影响已
> L81: - **多数据源（JDBC 抽象）**：连接与元数据读取基于 JDBC 标准 API，内置类型覆盖 MySQL / PostgreSQL / Oracle / ClickHouse / SQL Server / 达梦 / Ocea

## 星数曲线

```mermaid
xychart-beta
    title "MaloneTalk/DataAgent 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 78 --> 89
    line [79, 80, 81, 82, 85, 87, 86, 87, 88]
```

2026-11-20 79 → 2026-12-19 88（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4443e90ec5d7` · [字段定义](../../DATASET.md)*
