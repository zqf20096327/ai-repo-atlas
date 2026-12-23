# semantica-agi/semantica

⭐ 15,165 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/semantica-agi/semantica) · [官网](https://getsemantica.ai) · 组织维护

**为企业在 LLM 之下构建可追溯 Context Graph 的语义层**

定位为运行在 LLM、向量库与 agent 框架之下的语义/上下文层：从多源数据摄取（文件、数据库、Databricks、Snowflake、SAP、Kafka 等），经实体感知分块与 NER/关系/事件抽取构建知识图谱与 Context Graph，支持 RDF 与 LPG 多后端存储、Rete/Datalog/SPARQL 确定性推理、SHACL/OWL 本体治理与 W3C PROV-O 溯源。图谱构建与推理无需 LLM，LLM 调用可选且厂商中立。图构建、决策记录、决策因果链接与先例搜索均为一等对象，可导出为合规格式。面向高风险受监管领域。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 24,128 位贡献者
- 涨星:近 1 天 **+23**(自 20261016 起算)
- 安装:pypi 包 `semantica` 月下载 14,741
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 决策作为一等图节点：record_decision、因果链接与语义先例搜索
- W3C PROV-O 全量溯源，可导出 JSON/CSV/RDF
- 确定性推理：前向链、Rete、Datalog、SPARQL，无需 LLM
- RDF 与 LPG 多后端可替换：Oxigraph/Blazegraph/Jena 与 Neo4j/FalkorDB/AGE/Neptune

## 适用场景

- 给 agent 提供可查询的结构化上下文而非纯向量索引
- 受监管行业回答监管方'AI 为什么做这个决策'
- 把湖仓/数仓中的表构建为带血缘的知识图谱
- 多源脏数据建 KG 时做冲突检测与语义去重合并

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L54: Semantica is the semantic/context layer underneath your LLM, vector store, and agent framework: deterministic infra
> L82: - **Polyglot Graph Storage:** RDF (Oxigraph, Blazegraph, Jena, RDF4J) and Labeled Property Graphs (Neo4j, FalkorDB,
> L101: Semantica complements your existing stack rather than replacing it. Keep your LLM, vector store, and agent framewo

## 星数曲线

```mermaid
xychart-beta
    title "semantica-agi/semantica 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 14685 --> 15208
    line [14728, 14753, 14815, 14832, 14872, 14883, 14892, 14912, 14928, 14944, 14956, 14959, 14964, 14979, 15001, 15016, 15029, 15031, 15043, 15067, 15077, 15108, 15119, 15129, 15139, 15149, 15165]
```

2026-11-24 14,728 → 2026-12-23 15,165（+437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `2a128e085eb3` · [字段定义](../../DATASET.md)*
