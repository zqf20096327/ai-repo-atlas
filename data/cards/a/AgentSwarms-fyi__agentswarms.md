# AgentSwarms-fyi/agentswarms

⭐ 312 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/AgentSwarms-fyi/agentswarms) · [官网](https://agentswarms.fyi) · 组织维护

**自托管智能体与数据一体化平台：agent、RAG、ETL、湖仓与 BI**

自托管的 agentic AI 与数据平台，包含 agent 聊天、多智能体 swarm 画布、RAG 知识库与 MCP、ETL 管道、DuckDB-Parquet 湖仓、BI 仪表盘、AI 分析师和无代码机器学习。统一语义层、数据目录、IAM 与哈希链审计贯穿全部模块；分析师输出附 SQL 引用，模型输出附指标与漂移报告。需一个 Supabase 项目与一条 Docker 命令部署，使用用户自己的模型密钥。许可证为 Elastic License 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体 swarm 画布：图式编排 agent/路由/条件/循环/审批节点，支持 API 与定时运行
- 40 个数据连接器（22 数据库/仓库 + 18 SaaS 应用）与内置 DuckDB-Parquet 湖仓
- 无代码 ML：自动训练、指标/排行榜/漂移报告，模型可作为 agent 工具与评分 API
- RAG 知识库支持 pgvector 或 Qdrant、定时同步 Google Drive/Notion/SharePoint 等来源

## 适用场景

- 在自己基础设施上搭建数据分析与 BI 仪表盘
- 编排多智能体工作流并接入企业数据源
- 通过 AI 分析师用自然语言查询数据并获得可核查的 SQL
- 在湖仓表上做无代码的预测/聚类/异常检测训练

## 场景标签

`数据分析` `RAG` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L1: AgentSwarms — self-hosted agentic AI and data platform: AI agents, multi-agent swarms, RAG, ETL pipelines, a lakehou
> L24: Most agent platforms stop at the agent and leave the data to you. **AgentSwarms**
> L45: - **Any model, any warehouse** — OpenRouter, OpenAI, Anthropic, Gemini, Bedrock,

## 星数曲线

```mermaid
xychart-beta
    title "AgentSwarms-fyi/agentswarms 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 277 --> 315
    line [280, 295, 297, 298, 300, 301, 302, 303, 304, 305, 306, 310, 311, 312, 312]
```

2026-11-07 280 → 2026-12-07 312（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `789b28a9a9c9` · [字段定义](../../DATASET.md)*
