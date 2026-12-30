# invana/invana

⭐ 185 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/invana/invana) · [官网](https://invana.io/invana/) · 组织维护

**面向人与 AI Agent 的本体治理知识图谱平台**

在单一受治理的知识图谱上做决策智能：连接多种数据源建模，并让人与 Agent 在统一策略下工作。核心机制包括按字段 Hidden/Masked/Readable 的 Agent 访问策略、对每个 LLM/MCP 目的地的用量上限、每次调用记录与拒绝说明、签名证据包与审批流程；支持 Neo4j 等 5 种图数据库及 Cypher/Gremlin 双查询语言编译，提供本体编辑器（LinkML/OWL/SHACL/RDF 导入导出）、自然语言生成实时看板与 LLM 可观测性追踪。尚无正式发布版本，需 Docker 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按字段与目的地粒度的 Agent 访问策略、用量上限与审批机制
- 支持 Neo4j/Memgraph/ArcadeDB/JanusGraph/TinkerGraph 五种图数据库
- 本体编辑器支持 LinkML、OWL、SHACL、RDF 导入导出与一致性修复
- 每次 LLM 调用与查询可追踪，OpenTelemetry 日志/追踪/指标

## 适用场景

- 为多个 AI Agent 建立统一的数据访问与安全治理策略
- 在受治理的知识图谱上做业务智能分析与可视化看板
- 追踪审计 LLM 调用的用量、拒绝与失败记录

## 场景标签

`知识图谱` `LLM 可观测性` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The ontology-governed operating system for humans and AI agents.**
> L5: Decision intelligence on one governed knowledge graph: connect your sources, model them, and let people and agents
> L16: - **A cap on every destination** ✅: each LLM provider and MCP server gets at most what its cap allows, and the

## 星数曲线

```mermaid
xychart-beta
    title "invana/invana 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2026-12-30"]
    y-axis "stars" 182 --> 186
    line [183, 184, 185]
```

2026-12-03 183 → 2026-12-30 185（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `30ec95034140` · [字段定义](../../DATASET.md)*
