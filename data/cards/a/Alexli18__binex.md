# Alexli18/binex

⭐ 64 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Alexli18/binex) · [官网](https://alexli18.github.io/binex) · 个人维护

**本地运行的 AI agent 工作流可调试编排运行时**

Binex 是一个本地优先的 AI agent 工作流运行时，通过 Web 可视化编辑器（拖拽节点、Visual↔YAML 同步）和 CLI 构建、运行、调试多 agent DAG 流水线。关键机制包括：trace 时间线、运行间 diff 与 bisect、任意节点 replay/resume、artifact lineage 图、YAML 评测套件（含 LLM judge 校准）与成本预算控制。运行记录与产物仅存本地，无遥测；模型经 LiteLLM 接入 40+ 供应商。需 Python 3.11+，提供 pip 与 Docker 两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可拖拽的可视化工作流编辑器与 CLI 并存，支持 Visual↔YAML 双向同步
- trace/diff/bisect/replay 调试链路，支持从任意节点换模型重放
- YAML 评测套件：trials 通过率、LLM judge 与人工标注校准、CI 集成
- 本地优先：运行、提示词与输出仅存本机，无遥测，MIT 许可

## 适用场景

- 在本地构建和调试多 agent 流水线，追踪每个节点的输入输出与成本
- 为 agent 工作流建立回归测试基线，在 CI 中拦截质量退化
- 比较两次运行的差异并定位首个分歧节点
- 通过 MCP 将工作流暴露给 Claude Code、Cursor 等编码 agent 调用

## 场景标签

`Agent 框架` `多智能体` `模型评测` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L45: Binex is an **open-source, local-first** runtime for AI agent workflows. No Binex cloud, no telemetry, no vendor lo
> L65: LangGraph, CrewAI, and AutoGen are frameworks for **building** agents. Binex is a
> L282: |`llm://`|LLM via LiteLLM (40+ providers)|

## 星数曲线

```mermaid
xychart-beta
    title "Alexli18/binex 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 62 --> 65
    line [64, 63, 64, 64]
```

2026-11-24 64 → 2026-12-23 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e631ee9b43d6` · [字段定义](../../DATASET.md)*
