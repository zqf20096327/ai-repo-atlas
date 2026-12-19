# oracle/locus

⭐ 26 · Python · UPL-1.0 · 推送 2026-12-18 · [GitHub](https://github.com/oracle/locus) · [官网](https://locusagents.ai/) · 组织维护

**给开发者用的多 Agent 编排 SDK，每个关键动作前设准入门**

Oracle 开源（UPL-1.0）的 Python 多 Agent 推理编排 SDK，提供单一 Agent 类与八种组合形态（管道、编排器、群体、交接、状态图、辩论、认知路由、A2A）。核心机制是每个关键动作前的 admit()/approve() 准入门、哈希链审计记录、基于 OCI 生成式 AI 沙箱的代码执行隔离，以及 GSAR 分层接地推理。原生集成 OCI Generative AI、Dedicated AI Clusters 与 Oracle Database 26ai（RAG、检查点、长期记忆）。各后端均为可选 extra，Python 3.11–3.14。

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

- 每个关键动作前的 admit()/approve() 准入门与哈希链审计
- 八种多 Agent 形态复用同一 Agent 类（管道/编排器/群体/图/辩论/路由/A2A）
- 原生集成 OCI Generative AI 与 Oracle Database 26ai（RAG、检查点、记忆）
- 12 种向量存储与 MCP 工具、OpenTelemetry 可观测性

## 适用场景

- 给执行退款、部署、授权等敏感操作的 Agent 加人工审批关卡
- 在 Oracle Database 26ai 上用自有文档构建 RAG Agent
- 编排多个 Agent 协作完成诊断、升级、分工任务
- 用离线模型替身做确定性单元测试与回归评测

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L6:  One <code>Agent</code> class, eight ways to combine agents, Oracle Cloud underneath. Around the model, the agentic 
> L8:  Tools, memory, RAG, observability, guardrails, <code>admit()</code> in front of every consequential action. Pipelin
> L166: |**Model providers**|`oci:`, `openai:`, `anthropic:` native; `gemini:`, `openrouter:`, `together:`, `runpod:`, `gr

## 星数曲线

```mermaid
xychart-beta
    title "oracle/locus 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 20 --> 27
    line [21, 22, 24, 25, 26]
```

2026-12-09 21 → 2026-12-19 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0b30e07e472a` · [字段定义](../../DATASET.md)*
