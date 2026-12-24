# oracle/locus

⭐ 29 · Python · UPL-1.0 · 推送 2026-12-23 · [GitHub](https://github.com/oracle/locus) · [官网](https://locusagents.ai/) · 组织维护

**Oracle 出品的多智能体编排 SDK，含动作准入门控**

Python SDK，提供单一 Agent 类与八种多智能体组合形态（流水线、编排器、群集、交接、状态图、辩论、认知路由、A2A），在每次关键动作前执行 admit() 准入门控并记录哈希链审计。工具、记忆、RAG、护栏、OpenTelemetry 可观测性内置于运行时；OCI Generative AI 与 Oracle Database 26ai 为一等集成（向量检索、检查点、长期记忆）。附带终端编码代理 Locus Code，Python 3.11–3.14，UPL-1.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- admit()/approve() 准入门控作用于每个关键动作，带哈希链审计记录
- 八种多智能体形态共用同一 Agent 类与事件流
- Oracle Database 26ai 原生 VECTOR 列 RAG、检查点与跨线程长期记忆
- GSAR 接地推理：对每个声明判定 grounded/ungrounded 并按阈值重生成或弃答

## 适用场景

- 退款、部署等敏感操作需人工审批后再执行的多智能体工作流
- 基于自有文档在 Oracle Database 26ai 上构建 RAG 代理
- 用本地模型（Ollama/vLLM/LM Studio）无 API key 运行代理
- 将代理部署到 Kubernetes 或 serverless 并接入已有观测面板

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L1: Oracle Generative AI Multi-Agent Reasoning Orchestrator SDK · pip install locus-sdk · Built inside Oracle · github.c
> L8:  Tools, memory, RAG, observability, guardrails, <code>admit()</code> in front of every consequential action. Pipelin
> L120: Every shape runs the same `Agent`, emits the same events, and checkpoints to the same backends.

## 星数曲线

```mermaid
xychart-beta
    title "oracle/locus 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 30
    line [21, 22, 24, 25, 26, 28, 29, 29]
```

2026-12-09 21 → 2026-12-24 29（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d37786d599e2` · [字段定义](../../DATASET.md)*
