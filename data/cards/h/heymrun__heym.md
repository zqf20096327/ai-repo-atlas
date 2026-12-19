# heymrun/heym

⭐ 1,532 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/heymrun/heym) · [官网](https://heym.run) · 个人维护

**自托管的 agent 编排运行时平台：构建、运行并审计 agentic 系统**

Heym 提供一个可部署在自有基础设施（Docker/k8s）上的 agentic 运行时与平台，覆盖 Build → Orchestrate → Run → Observe → Evaluate → Control → Expose 全生命周期。用户可在画布上可视化编排 agent 与确定性工作流，或用 AI Assistant 从自然语言生成；运行时以图方式执行，支持并行分支、重试、人类审批检查点，并记录执行历史、traces、token 与模型成本。工作流可通过 REST/SSE/MCP/聊天 Portal 调用。依赖 Bun、Python 3.11+、UV 与 Docker。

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

- 可视化画布与 AI 生成工作流，支持多 agent 编排与并行子 agent 调用
- 人类审批检查点：暂停 agent 执行，人工决策后从快照恢复
- 执行历史、traces、token/USD 成本统计与 OpenTelemetry 导出
- 跨模型 prompt 评测与工作流分析报告

## 适用场景

- 把多个 agent 与内部工具编排成带审批环节的业务流程
- 将工作流发布为 MCP 工具或聊天界面供应用调用
- 对 prompt 和模型组合做可复现评测并对比结果
- 在自有基础设施上运行并监控 agent 执行成本

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Heym is a self-hosted runtime and platform for building, orchestrating, running, observing, evaluating, and control
> L37: In Heym, a workflow defines how agents, deterministic steps, tools, and data work together. The runtime executes th
> L43: ## One Runtime for the Agent Lifecycle

## 星数曲线

```mermaid
xychart-beta
    title "heymrun/heym 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1482 --> 2110
    line [1789, 1817, 1824, 1844, 1856, 1833, 1842, 1849, 1803, 1847, 1946, 2003, 2030, 2013, 2012, 2009, 2040, 2058, 1807, 1863, 1889, 1924, 1534, 1534]
```

2026-11-20 1,789 → 2026-12-19 1,534（-255）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d1e661b57745` · [字段定义](../../DATASET.md)*
