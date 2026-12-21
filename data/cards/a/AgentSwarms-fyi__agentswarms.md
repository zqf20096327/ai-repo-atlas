# AgentSwarms-fyi/agentswarms

⭐ 318 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/AgentSwarms-fyi/agentswarms) · [官网](https://agentswarms.fyi) · 组织维护

**自托管的数据+多智能体 AI 平台：BI、ETL、湖仓、RAG 与审批式 Agent**

在一个自托管平台上整合数据连接、ETL 管道、湖仓（Parquet/DuckDB）、BI 仪表盘、语义层、无代码机器学习和多智能体工作流，数据与应用均部署在用户自有基础设施上，使用自有数据库与对象存储。AI 部分包括带 SQL 展示与自检的 AI 分析师、可画布编排的 Agent 工作流（含人工审批步骤）、Agent Chat 生成文档、RAG 知识库及 AI 调用追踪（模型/token/成本）。面向企业与技术人员，许可证为 Elastic License 2.0，管理员免费、团队成员按席位收费，通过 Docker Compose 或 Kubernetes 部署。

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

- AI 分析师规划问题、生成并运行 SQL、自检并对每个数字给出步骤引用
- 多智能体画布工作流（Agent/路由/循环/工具/审批步骤），可从画布、API 或定时任务运行
- 40 个数据连接器与湖仓（DuckDB + Parquet + pgvector/Qdrant 检索）
- 提供 OpenAI 兼容端点网关、MCP 服务器进出及导出到 LangGraph/CrewAI

## 适用场景

- 财务月度报表自动生成 PDF 并解释数字变动原因
- 客服工单由 Agent 分类起草、经人工审批后发送
- 自助搭建带治理的 BI 仪表盘与语义层指标
- 在自有基础设施上运行 RAG 知识库与多智能体工作流

## 场景标签

`多智能体` `工作流自动化` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L1: AgentSwarms — self-hosted agentic AI and data platform: AI agents, multi-agent swarms, RAG, ETL pipelines, a lakehou
> L51:  AI analyst — plans a question into steps, writes and runs the SQL, checks its own work, and cites a step for every
> L122: - An **OpenAI-compatible endpoint** at `/api/v1/chat/completions` in front of your agents and models, with scoped 

## 星数曲线

```mermaid
xychart-beta
    title "AgentSwarms-fyi/agentswarms 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 301 --> 319
    line [302, 303, 304, 305, 306, 310, 311, 312, 313, 314, 315, 317, 318, 318]
```

2026-11-22 302 → 2026-12-21 318（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `536caf6b30d1` · [字段定义](../../DATASET.md)*
