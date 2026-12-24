# MaloneTalk/DataAgent

⭐ 90 · Java · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/MaloneTalk/DataAgent) · 组织维护 · 中文 README

**让业务人员用中文提问并完成数据查询与分析的智能体**

面向业务人员的自然语言问数智能体：将中文问题转为 SQL 或 Python 分析代码，在 JDBC 接入的业务库执行，流式返回结果与交互图表。核心机制是语义层——按领域组织表、列、关系与指标口径，将业务语言映射到数据表示，不使用向量索引。支持多模型切换、同会话多数据源、运行时安装 JDBC 驱动、角色与表列级权限、CSV 导入分析及 OpenTelemetry 可观测。以 Docker Compose 部署，后端 Java、前端 Vue3；亦可经 CLI、Skill 或 DSH 插件供外部 Agent 调用。项目自述仍在迭代完善中。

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

- 语义层将业务语言映射到表列与指标口径，不依赖向量检索
- JDBC 标准接入多数据源，支持运行时按 Maven 坐标安装驱动（MySQL/PostgreSQL/Oracle/ClickHouse/达梦/OceanBase 等模板）
- 内置 OpenAI 兼容/Ollama/DashScope/Anthropic/Gemini 等提供商接口，可按会话切换模型
- 提供 CLI、SKILL.md 与 DeepSeek Harness 插件三种外部 Agent 接入方式

## 适用场景

- 业务人员用中文直接查询业务库数据并生成图表
- 在多个数据库之间做统一权限管控的自然语言分析
- 让编码类 Agent（Codex/Cursor/OpenCode）通过 Skill 调用问数与语义维护能力
- 对查询结果做相关性、回归等 Python 统计分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Data Agent** 是一个面向业务人员的自然语言数据分析智能体：你用中文提问，它把问题理解成 SQL 或 Python 分析代码、执行查询与统计计算，并以流式对话的方式把结果与分析返回给你。它内置**语义层**，把"业务语
> L84: - **自然语言查数**：基于 LLM + ReAct 工具调用，把自然语言转为 SQL 并在目标库执行；完整有界结果保存为 `result_id`，对话只展示最多 100 行预览，全程流式输出。
> L87: - **多数据源与运行时 JDBC 驱动**：连接与元数据读取基于 JDBC 标准 API，内置连接模板覆盖 MySQL / PostgreSQL / Oracle / ClickHouse / SQL Server / 达梦 /

## 星数曲线

```mermaid
xychart-beta
    title "MaloneTalk/DataAgent 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 78 --> 91
    line [79, 80, 81, 82, 85, 87, 86, 87, 88, 87, 89, 90, 90]
```

2026-11-25 79 → 2026-12-24 90（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `981738aac6c7` · [字段定义](../../DATASET.md)*
