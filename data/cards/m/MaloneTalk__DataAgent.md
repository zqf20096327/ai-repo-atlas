# MaloneTalk/DataAgent

⭐ 90 · Java · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/MaloneTalk/DataAgent) · 组织维护 · 中文 README

**让业务人员用中文提问查询数据库的自然语言数据分析智能体**

Java + Vue3 构建的自然语言问数系统：将中文问题经语义层映射为 SQL 或 Python 分析代码并执行，流式返回结果、统计与 ECharts 图表。核心机制包括按领域组织表列/关系/指标的语义层（不使用向量索引）、运行时按 Maven 坐标安装 JDBC 驱动以接入 MySQL/PostgreSQL/Oracle/ClickHouse 等多数据源、角色与表列级权限控制。支持 Docker Compose 部署及通过 CLI/DSH 插件接入外部 Agent，AGPLv3 许可，项目自述仍在迭代中。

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

- 语义层将业务语言映射到表列、关系与指标口径，不使用向量索引
- 运行时 JDBC 驱动管理，连接模板覆盖 8 种数据库及自定义模板
- 自然语言转 SQL 与 Python 统计分析（相关性/回归/分布检验），全程流式输出
- 表列级权限、表白名单与隐藏列黑名单，角色可复制与套用预设

## 适用场景

- 业务人员直接用中文查询各区域销售额等指标并生成图表
- 接入多种异构数据库做统一的自然语言问数入口
- 通过外部 Agent（如 Codex、Cursor）调用问数与语义维护工具
- 企业内按角色和表列范围控制数据可见性的多人分析平台

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: > An LLM-powered data query agent that maps business language to data through a semantic layer.
> L9: **Data Agent** 是一个面向业务人员的自然语言数据分析智能体：你用中文提问，它把问题理解成 SQL 或 Python 分析代码、执行查询与统计计算，并以流式对话的方式把结果与分析返回给你。它内置**语义层**，把"业务语
> L86: - **多模型可切换**：内置 OpenAI 兼容接口 / Ollama / 通义 DashScope / Anthropic / Gemini 等提供商，可在前端维护接入点与模型配置、测试连接并按会话选择模型，换底座模型不影响已

## 星数曲线

```mermaid
xychart-beta
    title "MaloneTalk/DataAgent 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 79 --> 91
    line [80, 81, 82, 85, 87, 86, 87, 88, 87, 89, 90, 90]
```

2026-11-28 80 → 2026-12-27 90（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fb7e25e99384` · [字段定义](../../DATASET.md)*
