# AgentSwarms-fyi/agentswarms

⭐ 315 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/AgentSwarms-fyi/agentswarms) · [官网](https://agentswarms.fyi) · 组织维护

**自托管的 Agent 构建与数据平台：AI agents、RAG、ETL、lakehouse 与 BI 一体**

source-available 的自托管平台，两侧能力合于一体：一侧是 agent 聊天、多 agent 工作流画布、RAG 知识库与 MCP；另一侧是 ETL 管道、DuckDB/Parquet lakehouse、BI 仪表盘、展示 SQL 出处的 AI 分析师，以及基于自身表的无代码机器学习。统一由语义层、带血缘的 catalog、IAM 与哈希链审计日志治理。模型走用户自己的 key，运行依赖一个 Supabase 项目和一条 Docker 命令。许可为 Elastic License 2.0，另有 hosted 版本划分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 工作流以图形式编排，可从画布、API 或定时任务运行，支持人工审批节点
- AI 分析师将问题规划为步骤、生成并执行 SQL，每个数字可溯源到步骤
- 40 个数据连接器（22 数据库/仓库 + 18 SaaS 应用）与自建 lakehouse
- 无代码 ML：自动训练、评估、注册、打分回写并报告漂移

## 适用场景

- 在企业自有基础设施上搭建多 agent 工作流与 RAG 知识库
- 把散落的数据库与 SaaS 数据接入统一 lakehouse 并做 BI 分析
- 用自然语言问数并核对生成的 SQL
- 对业务表训练预测/聚类/异常检测模型并纳入注册管理

## 场景标签

`多智能体` `聊天机器人` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L1: AgentSwarms — self-hosted agentic AI and data platform: AI agents, multi-agent swarms, RAG, ETL pipelines, a lakehou
> L24: Most agent platforms stop at the agent and leave the data to you. **AgentSwarms**
> L45: - **Any model, any warehouse** — OpenRouter, OpenAI, Anthropic, Gemini, Bedrock,

## 星数曲线

```mermaid
xychart-beta
    title "AgentSwarms-fyi/agentswarms 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18"]
    y-axis "stars" 301 --> 316
    line [302, 303, 304, 305, 306, 310, 311, 312, 313, 314, 315, 315]
```

2026-11-19 302 → 2026-12-18 315（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a295d9a58941` · [字段定义](../../DATASET.md)*
