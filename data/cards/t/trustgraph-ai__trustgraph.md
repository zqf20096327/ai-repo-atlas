# trustgraph-ai/trustgraph

⭐ 3,629 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/trustgraph-ai/trustgraph) · [官网](https://TrustGraph.ai) · 组织维护

**面向企业的本体驱动 AI 基础设施平台：从数据摄取到应用交付**

以 W3C 本体标准（RDF/OWL/SHACL）为核心的开源 AI 基础设施平台，将本体接入数据摄取、检索、Agent 编排、安全策略、API 与 React UI 各层。提供三种检索模式（OntologyRAG、免配置 GraphRAG、混合 DocumentRAG），每个回答可追溯至源文档、本体规则与策略版本，并按单条数据评估访问策略。以 Docker/Podman/Kubernetes 容器集部署，Apache 2.0 许可。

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

- 本体引导抽取与违规事实拒绝，支持版本化本体
- 三种内置检索：OntologyRAG、零配置 GraphRAG、BM25+向量混合 RAG
- 逐条数据访问策略评估（Allowed/Filtered/Violation）与全链路溯源
- 内置 MCP server、SPARQL 1.1、REST、WebSocket、Python SDK 与 React UI 组件库

## 适用场景

- 把企业本体接入 RAG 与 Agent 流水线并落地治理
- 需要每个回答可追溯到源文档与策略版本的合规场景
- 本地或私有云自托管部署 AI 应用全栈

## 场景标签

`知识图谱` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: **TrustGraph replaces that entire fragmented stack with a single, comprehensive AI infrastructure platform built to
> L80: * **Production APIs & Protocols:** Native **MCP server** (with bearer-token auth for agents), **SPARQL 1.1** (30+ b

## 星数曲线

```mermaid
xychart-beta
    title "trustgraph-ai/trustgraph 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3219 --> 3663
    line [3256, 3308, 3338, 3360, 3405, 3435, 3458, 3480, 3490, 3506, 3508, 3509, 3519, 3533, 3532, 3538, 3541, 3547, 3556, 3561, 3574, 3595, 3598, 3603, 3613, 3622, 3626]
```

2026-11-25 3,256 → 2026-12-24 3,626（+370）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `ceb75a30680a` · [字段定义](../../DATASET.md)*
