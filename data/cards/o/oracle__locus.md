# oracle/locus

⭐ 30 · Python · UPL-1.0 · 推送 2026-12-26 · [GitHub](https://github.com/oracle/locus) · [官网](https://locusagents.ai/) · 组织维护

**多智能体编排 SDK：每个关键动作前置准入门**

Oracle 出品的 Python SDK（Python 3.11–3.14），围绕单一 Agent 类提供八种多智能体组合形态（管道、编排器、群集、交接、状态图、辩论、A2A、DeepAgent），并配套 agentic harness：工具、记忆、RAG、OpenTelemetry 可观测性、守护栏与 admit() 准入门及哈希链审计日志。一等支持 OCI Generative AI 与 Oracle Database 26ai（向量、线程、记忆、沙箱），其他模型通过 openai:/anthropic:/ollama: 等前缀切换。附带终端编码代理 Locus Code，用脚本安装。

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

- admit() 准入门：允许/人工审批/拒绝，配哈希链审计
- 同一 Agent 类支持八种多智能体形态
- OCI GenAI 沙箱运行编码 harness，命令与文件编辑不落宿主机
- 12 个向量库与 Oracle Database 26ai 原生向量/记忆集成

## 适用场景

- 退款、部署等关键操作需人工审批后再执行
- 在本地模型（Ollama/vLLM/llama.cpp）上跑无 API key 的多智能体工作流
- 基于自有文档在 Oracle Database 26ai 上构建 RAG 代理
- 为代理的每次模型与工具调用接入 OpenTelemetry 追踪

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L56: - **The agentic harness.** Tools, memory, RAG,
> L62:  orchestrator, swarm, handoff, graphs, debate, A2A, each running the same `Agent`.
> L230: - **Model providers.** `oci:`, `openai:` and

## 星数曲线

```mermaid
xychart-beta
    title "oracle/locus 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 20 --> 31
    line [21, 22, 24, 25, 26, 28, 29, 30, 30]
```

2026-12-09 21 → 2026-12-27 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a2e494a1f2b8` · [字段定义](../../DATASET.md)*
