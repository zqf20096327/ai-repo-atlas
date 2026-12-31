# Alexli18/binex

⭐ 65 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Alexli18/binex) · [官网](https://alexli18.github.io/binex) · 个人维护

**面向开发者的 AI agent 工作流本地运行时：构建、调试、回放**

本地优先的可调试 agent 工作流运行时，提供可视化 Web UI 与 CLI 两种操作方式。核心机制包括 DAG 流水线执行、artifact lineage 追踪、逐节点 trace/diff/bisect 调试、从任意节点回放与失败恢复、基于基线的回归评测（LLM judge 可对照人工标注校准）以及预算控制。模型接入经 LiteLLM 支持 40+ 提供商，另提供 A2A 协议、MCP 服务器与 CAO（CLI coding agent）等适配器。数据仅存本地，无遥测。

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

- trace/diff/bisect/replay 全套运行后调试能力，全部本地执行
- YAML 评测套件 + golden-run 基线回归门禁，LLM judge 可校准
- 通过 LiteLLM 接入 40+ 模型提供商，支持 Ollama 全本地运行
- 可暴露为 MCP 服务器供 Claude Code/Cursor 调用

## 适用场景

- 在本地构建和调试多 agent 工作流并追踪成本
- 为 agent 建立回归测试套件接入 CI
- 对已有 CrewAI/LangGraph 运行做观察式调试
- 预算受限场景下按成本上限控制运行

## 场景标签

`Agent 框架` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L45: Binex is an **open-source, local-first** runtime for AI agent workflows. No Binex cloud, no telemetry, no vendor lo
> L65: LangGraph, CrewAI, and AutoGen are frameworks for **building** agents. Binex is a
> L66: **debuggable runtime** — it competes on everything *after* "run": trace, cost,

## 星数曲线

```mermaid
xychart-beta
    title "Alexli18/binex 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-31"]
    y-axis "stars" 62 --> 66
    line [64, 63, 64, 65, 65]
```

2026-12-02 64 → 2026-12-31 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e5ba2cab5c74` · [字段定义](../../DATASET.md)*
