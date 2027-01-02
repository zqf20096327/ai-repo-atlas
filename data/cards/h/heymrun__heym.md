# heymrun/heym

⭐ 1,557 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/heymrun/heym) · [官网](https://heym.run) · 组织维护

**自托管 agentic 系统运行时：构建、编排、观测与人工管控**

自托管的 agent 系统运行时与平台，覆盖构建→编排→运行→观测→评估→管控→暴露的生命周期：可视化画布或 AI 生成工作流，组合 LLM/Agent 节点与确定性步骤，支持子 agent 并发、RAG 知识（Qdrant/pgvector）、MCP 工具接入、cron/webhook 触发、人工审批检查点、traces 与模型成本核算、OpenTelemetry 导出及 prompt 评测。技术栈为 FastAPI/Vue/Bun，通过 git clone 后运行 run.sh 本地启动，容器化部署面向 k8s/Docker。许可为 MIT 加 Commons Clause。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化画布与 AI Assistant 生成/修订工作流，支持多 agent 并发编排
- 人工审批检查点：暂停执行、保存快照、人工决策后恢复
- 执行历史、traces、token/USD 成本核算与 OpenTelemetry 导出
- 工作流可经 REST/SSE/MCP/Portal 聊天暴露，RAG 支持 Qdrant 或 pgvector

## 适用场景

- 在自己基础设施上编排多 agent 业务流程并保留人工审批
- 跟踪 agent 执行的 token、延迟与模型花费并设置告警
- 跨模型做可复现的 prompt 评测并对比结果
- 把工作流发布为 MCP 工具或聊天界面给团队使用

## 场景标签

`多智能体` `工作流自动化` `模型评测` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Heym is a self-hosted runtime and platform for building, orchestrating, running, observing, evaluating, and control
> L9:  Visually compose agents and deterministic workflows, or generate them with AI. Connect models, tools, MCP, company 
> L45: **Build → Orchestrate → Run → Observe → Evaluate → Control → Expose**

## 星数曲线

```mermaid
xychart-beta
    title "heymrun/heym 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1392 --> 2118
    line [2003, 2030, 2013, 2012, 2009, 2040, 2058, 1807, 1863, 1889, 1924, 1534, 1532, 1531, 1452, 1462, 1464, 1489, 1507, 1518, 1544, 1548, 1548]
```

2026-12-03 2,003 → 2027-01-02 1,548（-455）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `98d18cf2a6fe` · [字段定义](../../DATASET.md)*
