# Alexli18/binex

⭐ 65 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Alexli18/binex) · [官网](https://alexli18.github.io/binex) · 个人维护

**本地运行的可调试 AI agent 工作流编排运行时**

Binex 是一个开源、本地优先的 AI agent 工作流运行时，提供可视化拖拽编辑器与 CLI 双入口，支持 DAG 流水线、产物血缘、trace/diff/bisect/replay 等调试能力，以及基于基线的回归评测与 LLM judge 校准。模型接入经 LiteLLM 支持 40+ 提供商，亦支持 A2A/MCP/CAO 等多种 agent 适配器。数据仅存本地，无遥测；运行预算可按成本上限控制。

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

- 可视化拖拽编辑器与 YAML 双模式，节点含 LLM Agent/本地脚本/人工审批等类型
- trace/diff/bisect/replay 与产物血缘的全量本地调试
- YAML 评测套件：多次试验、LLM judge 与人工标注校准
- 经 LiteLLM 接入 OpenAI/Anthropic/Google/Ollama 等 40+ 模型来源

## 适用场景

- 本地构建和调试多 agent 工作流
- 在 CI 中用基线对比捕获 agent 回归
- 追踪每次运行的成本与执行时间线
- 将已有 CrewAI/LangGraph 运行接入调试而不迁移代码

## 场景标签

`Agent 框架` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L45: Binex is an **open-source, local-first** runtime for AI agent workflows. No Binex cloud, no telemetry, no vendor lo
> L65: LangGraph, CrewAI, and AutoGen are frameworks for **building** agents. Binex is a
> L66: **debuggable runtime** — it competes on everything *after* "run": trace, cost,

## 星数曲线

```mermaid
xychart-beta
    title "Alexli18/binex 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 62 --> 66
    line [64, 63, 64, 65, 65]
```

2026-11-28 64 → 2026-12-27 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c6fbc6f0caa7` · [字段定义](../../DATASET.md)*
