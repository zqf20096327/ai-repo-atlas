# AgentSwarms-fyi/agentswarms

⭐ 324 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/AgentSwarms-fyi/agentswarms) · [官网](https://agentswarms.fyi) · 组织维护

**自托管的 AI agent 与数据分析一体平台**

在自有基础设施上运行的一体化数据与 agent 平台，覆盖数据源连接（40 个连接器）、ETL 管道、Parquet 湖仓、BI 仪表盘、语义层、RAG 知识库、多 agent 工作流画布与无代码机器学习。AI 部分包括：可展示所执行 SQL 并自检的 AI 分析师、带人工审批步骤的 agent 流程、OpenAI 兼容的 AI 网关端点、每次 AI 调用的追踪（模型/token/成本）。面向企业与数据团队，部署依赖 Docker Compose 或 Helm/Kubernetes；许可证对管理员免费、团队成员按席位授权。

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

- 40 个数据连接器（22 数据库 + 18 应用）与可视化 ETL 画布
- AI 分析师生成 SQL 并自检，每个数字可溯源引用
- 多 agent 工作流画布支持人工审批步骤与检查点恢复
- OpenAI 兼容网关端点及向 LangGraph/CrewAI 导出 swarm

## 适用场景

- 财务团队做预算-实际对比仪表盘并解释数字变动原因
- 客服工单分类与回复起草（人工审批后发出）
- 在自有服务器上搭建数据仓库、目录与 BI 报表
- 用无代码方式对湖仓表做预测、聚类与异常检测

## 场景标签

`多智能体` `数据分析` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L1: AgentSwarms — self-hosted agentic AI and data platform: AI agents, multi-agent swarms, RAG, ETL pipelines, a lakehou
> L48:  Dashboards and reports — multi-page dashboards with 38 visual types, paginated reports, schedules that email a PDF
> L51:  AI analyst — plans a question into steps, writes and runs the SQL, checks its own work, and cites a step for every

## 星数曲线

```mermaid
xychart-beta
    title "AgentSwarms-fyi/agentswarms 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 305 --> 325
    line [306, 310, 311, 312, 313, 314, 315, 317, 318, 321, 322, 323, 324, 324]
```

2026-11-29 306 → 2026-12-28 324（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 low · 依据 README sha `2fb50b6d9a44` · [字段定义](../../DATASET.md)*
