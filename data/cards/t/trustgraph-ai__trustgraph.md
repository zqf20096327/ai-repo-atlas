# trustgraph-ai/trustgraph

⭐ 3,506 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/trustgraph-ai/trustgraph) · [官网](https://TrustGraph.ai) · 组织维护

**面向 AI agent 的开源本体超图运行时平台**

TrustGraph 是面向部署 AI agent 的企业的开源超图平台，基于 W3C 标准（RDF、RDF-star、OWL、SHACL、PROV-O）将知识、本体、业务逻辑、流程、提示词、配置、策略与审计轨迹统一存储在同一超图中，并提供基于 SHACL-AF 的查询与远程检索策略过滤、跨维度 PROV-O 溯源、OntologyRAG/GraphRAG 提取、agent 编排与 MCP server。部署以 Docker/Podman/Kubernetes 容器为主，通过 npx 配置工具生成部署文件。README 注明它不是完整 OWL 推理器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多维度超图存储：知识、本体、流程、提示词、策略、审计统一于单一 store 并支持 named graph 版本化
- 基于 SHACL-AF 的逐节点查询/远程检索策略评估（Allowed/Filtered/Violation）
- PROV-O 跨维度溯源与推理轨迹，可经 SPARQL 跨 named graph 查询
- agent 编排（ReAct、Plan-then-Execute、Supervisor）与 MCP server、REST/WS/Python/TS SDK

## 适用场景

- 为高风险决策场景的 AI agent 统一治理知识、策略与审计轨迹
- 用本体指导文档知识提取并做 GraphRAG 问答
- 通过 MCP server 让 agent 查询图谱与结构化数据
- 跨云/本地环境以容器化方式自托管部署知识平台

## 场景标签

`知识图谱` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: For enterprises deploying AI agents where decisions carry real risk, TrustGraph is the open-source **hypergraph pla
> L95: * **Agent orchestrator** with ReAct, Plan-then-Execute, and Supervisor patterns.
> L131: * **LLMs:** All major LLM APIs, including OpenAI and compatible providers, Claude, Gemini (GCP and AI Studio), Nea

## 星数曲线

```mermaid
xychart-beta
    title "trustgraph-ai/trustgraph 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2764 --> 3573
    line [2861, 2831, 2902, 2906, 2908, 2911, 2917, 2921, 2922, 2926, 2934, 2939, 2940, 3074, 3185, 3218, 3256, 3308, 3338, 3360, 3405, 3435, 3458, 3480, 3490, 3506]
```

2026-11-02 2,861 → 2026-12-05 3,506（+645）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e1cc607f6af9` · [字段定义](../../DATASET.md)*
