# trustgraph-ai/trustgraph

⭐ 3,509 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/trustgraph-ai/trustgraph) · [官网](https://TrustGraph.ai) · 组织维护

**给企业 AI agent 的开源本体超图平台，统一知识与治理**

基于 W3C 标准（RDF、RDF-star、OWL、SHACL、PROV-O）的开源超图平台，将领域知识、本体、业务逻辑、流程、提示词、配置、策略与审计轨迹存入同一存储，并提供版本化 named graph、SHACL-AF 查询与远程检索过滤、PROV-O 溯源追踪、GraphRAG/DocumentRAG 混合检索、ReAct 等 agent 编排模式及 MCP server。以 Docker/Podman/Kubernetes 容器部署，Apache 2.0 许可，附 Python SDK、TypeScript 库与 tg-* CLI。README 注明非完整 OWL 推理器。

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

- named graph 维度实现本体、流程、提示词、策略的版本化与跨图关联
- SHACL-AF 策略逐节点评估查询与远程检索，输出 Allowed/Filtered/Violation
- PROV-O 溯源将答案追踪至文档块、本体、配置与策略评估
- 提供 MCP server、SPARQL 1.1 服务、REST/WebSocket/Python/TS 接口与 CLI

## 适用场景

- 企业 agent 的知识、策略与审计统一存储与治理
- 带访问控制与溯源的知识图谱问答（GraphRAG）
- 文档抽取知识图谱并按本体约束校验三元组
- 自托管部署且可跨云迁移的 agent 知识底座

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L17: Ontologies aren't a magic bullet that will transform hallucinating LLMs into deterministic workflows. They can help
> L97: * **Agent orchestrator** with ReAct, Plan-then-Execute, and Supervisor patterns.
> L98: * **MCP server** with tools for graph queries, SPARQL, GraphQL over structured data, and embeddings, with bearer-to

## 星数曲线

```mermaid
xychart-beta
    title "trustgraph-ai/trustgraph 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2764 --> 3576
    line [2831, 2902, 2906, 2908, 2911, 2917, 2921, 2922, 2926, 2934, 2939, 2940, 3074, 3185, 3218, 3256, 3308, 3338, 3360, 3405, 3435, 3458, 3480, 3490, 3506, 3508, 3509]
```

2026-11-07 2,831 → 2026-12-07 3,509（+678）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c702d590aa8d` · [字段定义](../../DATASET.md)*
