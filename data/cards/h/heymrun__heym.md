# heymrun/heym

⭐ 1,507 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/heymrun/heym) · [官网](https://heym.run) · 组织维护

**自托管 agent 系统运行时：编排、运行、观测并控制 AI 工作流**

Heym 是一个自托管的 agentic 系统运行时与平台，覆盖 Build→Orchestrate→Run→Observe→Evaluate→Control→Expose 全生命周期：可视化画布编排 agent 与确定性工作流，支持多 agent 并行调度、RAG 知识检索、MCP 工具接入、人工审批检查点、执行追踪与模型成本计算、跨模型 prompt 评测，并通过 REST/SSE/MCP/聊天门户对外暴露工作流。通过 git clone 源码脚本本地运行，需 Bun、Python 3.11+、UV、Docker 与 PostgreSQL，也可按容器方式部署到自有 k8s/Docker 基础设施。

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

- 可视化画布与 AI 生成方式编排多 agent 工作流
- 人工审批检查点：暂停执行、人工决策后从快照恢复
- 执行追踪、token/USD 成本计算与 OpenTelemetry 导出
- REST/SSE/MCP/聊天门户多途径暴露工作流

## 适用场景

- 在自有服务器上编排和运行多 agent 业务流程
- 关键节点需要人工审批后继续执行的自动化
- 对比多模型 prompt 评测并追踪模型调用成本
- 把工作流发布为 MCP 工具或聊天界面给团队使用

## 场景标签

`多智能体` `工作流自动化` `模型评测` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Heym is a self-hosted runtime and platform for building, orchestrating, running, observing, evaluating, and control
> L45: **Build → Orchestrate → Run → Observe → Evaluate → Control → Expose**

## 星数曲线

```mermaid
xychart-beta
    title "heymrun/heym 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1392 --> 2118
    line [1842, 1849, 1803, 1847, 1946, 2003, 2030, 2013, 2012, 2009, 2040, 2058, 1807, 1863, 1889, 1924, 1534, 1532, 1531, 1452, 1462, 1464, 1489, 1507]
```

2026-11-27 1,842 → 2026-12-26 1,507（-335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6e69587d1b3c` · [字段定义](../../DATASET.md)*
