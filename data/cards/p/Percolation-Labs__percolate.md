# Percolation-Labs/percolate

⭐ 60 · PLpgSQL · MIT · 推送 2026-11-20 · [GitHub](https://github.com/Percolation-Labs/percolate) · [官网](https://percolation-labs.github.io/get-percolate) · 组织维护

**Postgres 内的 AI 工作流引擎与 agent 记忆扩展**

Percolate 是一个 Postgres 扩展（SQL + Rust pgrx 解析器）及配套的 percolate-core Python 运行时：agent、工作流、运行记录与文档都以行的形式存于 Postgres，用户通过 SQL 与 psql 定义、启动、审批、查询和检查全部流程。工作流用 YAML 编译为行，P8QL 提供模糊查找与全文检索查询；Agent Runtime 基于多层 Pydantic AI，worker 与 runtime 均无自有状态，中断后可从行恢复。提供 Docker Compose、Kubernetes Helm 图表与安装到自有 PostgreSQL 19 三种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 与工作流以行存储，全程由 SQL 驱动，runtime 无自有状态、可断点续跑
- P8QL 查询语言支持模糊实体查找与全文索引检索
- 工作流支持并行步骤、人工审批信号（signal_task）与失败重试
- Agent 定义为行，改模型或提示词只需 UPDATE，无需重新部署

## 适用场景

- 在 Postgres 中编排带人工审批环节的 agent 工作流
- 从对话与文档构建可按日期查询的 agent 记忆
- 需要运行历史可追溯、可用 SQL 联查的自动化流程
- 从 LangGraph/Mem0/Zep 迁移到 SQL 化的工作流与记忆方案

## 场景标签

`Agent 框架` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Percolate is a Postgres extension for AI workflows and agent memory. Agents, workflows, their runs and the documents
> L4: they read are rows, and you drive all of it with SQL. A worker and an agent runtime sit underneath and do the callin
> L16: 2. If you use LangGraph and want durable workflows and agents in SQL, read

## 星数曲线

```mermaid
xychart-beta
    title "Percolation-Labs/percolate 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 59 --> 62
    line [60, 61, 60, 60]
```

2026-11-02 60 → 2026-12-05 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b75387174065` · [字段定义](../../DATASET.md)*
