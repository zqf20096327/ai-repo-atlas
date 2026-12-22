# Alexli18/binex

⭐ 64 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Alexli18/binex) · [官网](https://alexli18.github.io/binex) · 个人维护

**面向开发者的可调试 AI agent 工作流运行时**

Binex 是完全本地运行的 AI agent 工作流编排与调试运行时，提供可视化拖拽编辑器与 CLI 两套操作界面。工作流以 DAG 组织，6 种节点类型（LLM Agent、本地脚本、人工输入/审批/输出、A2A Agent）和 9 种 agentic 模式节点。核心能力集中在“运行之后”的环节：trace 时间线、逐节点成本统计、两次运行的 diff 与 bisect、单节点 replay，以及基于 eval 套件与 golden run 的回归门禁。通过 LiteLLM 接入 40+ 模型提供商，支持 LangChain/CrewAI/AutoGen 适配器与 MCP 服务器，需 Python 3.11+。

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

- DAG 工作流 + trace/diff/bisect/replay 全链路调试，逐节点成本可见
- 9 种 agentic 模式节点（critic/debate/reflexion/plan_execute 等）展开为子 DAG
- eval 套件 + golden-run diff 的回归门禁，可接入 CI
- 经 MCP server 暴露 10 个工具供 Claude Code/Cursor 等编码 agent 调用

## 适用场景

- 本地可视化搭建和调试多 agent 流水线
- agent 工作流的回归测试与 CI 门禁
- 对既有 CrewAI/LangGraph 运行做事后 debug 而不迁移代码
- 按节点预算管控 LLM 调用成本

## 场景标签

`Agent 框架` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L44: Binex is an **open-source, fully local** runtime for AI agent workflows. No cloud. No telemetry. No vendor lock-in.
> L63: LangGraph, CrewAI, and AutoGen are frameworks for **building** agents. Binex is a
> L240: |`llm://`|LLM via LiteLLM (40+ providers)|

## 星数曲线

```mermaid
xychart-beta
    title "Alexli18/binex 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 62 --> 65
    line [64, 63, 64, 64]
```

2026-11-23 64 → 2026-12-22 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c174b7ca95a1` · [字段定义](../../DATASET.md)*
