# AgentSwarms-fyi/agentswarms

⭐ 318 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/AgentSwarms-fyi/agentswarms) · [官网](https://agentswarms.fyi) · 组织维护

**自托管数据与多智能体平台：湖仓、BI、RAG、ETL 集成**

部署在自有基础设施上的统一数据与 AI 平台，涵盖数据连接、ETL 管道、Parquet 湖仓、BI 仪表盘、语义层、RAG 知识库、多智能体工作流与无代码机器学习。AI 分析师将问题拆解为步骤、生成并运行 SQL、自检结果并为每个数字提供引用；智能体的对外动作需经人工审批步骤放行。数据存于用户自己的 Postgres 与对象存储，模型调用使用用户自备密钥。管理员免费使用，团队成员按席位授权，通过许可证密钥开通。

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

- 多智能体画布工作流：智能体、路由、循环、工具与人工审批步骤，支持画布/API/定时触发
- AI 分析师：规划步骤、编写运行 SQL、自检工作并逐步引用
- 40 个数据连接器（22 数据库/仓库 + 18 应用），只读查询、加密凭据
- 提供 OpenAI 兼容端点（AI 网关）、MCP 服务器、A2A 端点，swarm 可导出到 LangGraph/CrewAI

## 适用场景

- 财务月度报表打包并以 PDF 邮件发送，追查数字变动原因
- 客服工单自动分类、草拟回复并经人工审批后发送
- 在自建湖仓表上做无代码预测、预测、聚类与异常检测
- 统一指标定义，让仪表盘与智能体使用同一套语义层

## 场景标签

`多智能体` `工作流自动化` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L1: AgentSwarms — self-hosted agentic AI and data platform: AI agents, multi-agent swarms, RAG, ETL pipelines, a lakehou
> L51:  AI analyst — plans a question into steps, writes and runs the SQL, checks its own work, and cites a step for every
> L54:  Agent workflows — agents, routers, loops, tools and approval steps on a canvas; run from the canvas, the API or a 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `517c33edbc81` · [字段定义](../../DATASET.md)*
