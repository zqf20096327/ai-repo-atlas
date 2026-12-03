# trustgraph-ai/trustgraph

⭐ 3,480 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/trustgraph-ai/trustgraph) · [官网](https://TrustGraph.ai) · 组织维护

**供企业部署 AI 代理的开源本体超图知识运行时**

TrustGraph 是面向 AI 代理的开源本体超图平台，将领域知识、OWL 本体、业务逻辑、流程、提示词、配置、策略与审计线索统一存入基于 W3C 标准（RDF、RDF-star、命名图、SHACL、PROV-O）的单一存储，并按策略控制代理与用户的访问。核心机制包括：命名图实现原生版本管理、OntologyRAG 用本体引导抽取并用约束校验三元组、SHACL-AF 策略对每次查询逐节点评估、PROV-O 跨维度溯源提供可解释追踪。通过 Docker/Podman/Kubernetes 部署，提供 REST、SPARQL、MCP、Python SDK 与 CLI。限制：非完整 OWL 推理器。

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

- 以命名图实现的超图多维数据模型，支持本体/逻辑/提示词/策略的原生版本管理
- OntologyRAG 用版本化本体引导抽取，三元组经域/值域约束校验
- SHACL-AF 策略对每次查询与远程检索逐节点评估（Allowed/Filtered/Violation）
- PROV-O 跨维度溯源与 GraphRAG/DocumentRAG 推理追踪

## 适用场景

- 为高风险决策的企业 AI 代理提供可审计的知识存储与访问治理
- 将文档抽取为本体约束下的知识图谱并支持 GraphRAG 查询
- 需要对每个回答追溯到来源、本体版本与策略评估的可解释场景
- 在自有云或本地部署并完全掌控知识资产与模型选择

## 场景标签

`知识图谱` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: ### The open source ontology hypergraph runtime for AI agents
> L17: For enterprises deploying AI agents where decisions carry real risk, TrustGraph is the open-source **hypergraph pla
> L95: * **Agent orchestrator** with ReAct, Plan-then-Execute, and Supervisor patterns.

## 星数曲线

```mermaid
xychart-beta
    title "trustgraph-ai/trustgraph 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 2767 --> 3544
    line [2854, 2859, 2861, 2831, 2902, 2906, 2908, 2911, 2917, 2921, 2922, 2926, 2934, 2939, 2940, 3074, 3185, 3218, 3256, 3308, 3338, 3360, 3405, 3435, 3458, 3480]
```

2026-10-31 2,854 → 2026-12-03 3,480（+626）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2787dd810ef7` · [字段定义](../../DATASET.md)*
