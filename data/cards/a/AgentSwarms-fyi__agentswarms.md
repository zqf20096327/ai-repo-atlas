# AgentSwarms-fyi/agentswarms

⭐ 318 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/AgentSwarms-fyi/agentswarms) · [官网](https://agentswarms.fyi) · 组织维护

**自托管数据与 AI 代理平台：BI、ETL、湖仓与多代理工作流一体**

部署在自有基础设施上的统一数据平台，包含数据连接器（40 个）、ETL 流水线、Parquet 湖仓、BI 仪表盘、语义层、无代码机器学习，以及 AI 分析师与多代理工作流：AI 分析师将问题拆解为步骤、生成并运行 SQL、自查并给出引用，代理工作流在画布上编排代理、路由、循环、工具与人审批准步骤。基于 Supabase/DuckDB/pgvector 构建，经 Docker Compose、Helm 或 Terraform 部署。许可为管理员免费、团队成员按席位授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 分析师：拆解问题、生成运行 SQL、自查并逐数字引用
- 多代理工作流画布，支持人审批准步骤与断点恢复
- OpenAI 兼容端点作为 AI 网关，支持 Ollama/vLLM 自托管模型
- 40 个数据连接器与 Parquet 湖仓（快照与时间旅行）

## 适用场景

- 财务月度报表生成与差异原因追溯
- 客服工单自动分类起草，人工批准后发送
- 自助式 BI 仪表盘与指标语义层管理
- 数据目录、血缘追踪与 PII 标记

## 场景标签

`工作流自动化` `数据分析` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: AgentSwarms — self-hosted agentic AI and data platform: AI agents, multi-agent swarms, RAG, ETL pipelines, a lakehou
> L51:  AI analyst — plans a question into steps, writes and runs the SQL, checks its own work, and cites a step for every
> L66:  ML Models — no-code machine learning on your lakehouse tables: predict, forecast, cluster and flag anomalies, watc

## 星数曲线

```mermaid
xychart-beta
    title "AgentSwarms-fyi/agentswarms 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 302 --> 319
    line [303, 304, 305, 306, 310, 311, 312, 313, 314, 315, 317, 318, 318]
```

2026-11-23 303 → 2026-12-22 318（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a7ed9faad3a6` · [字段定义](../../DATASET.md)*
