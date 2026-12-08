# invana/invana

⭐ 183 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/invana/invana) · [官网](https://invana.io/invana/) · 组织维护

**人与 AI agent 共用的本体治理知识图谱操作系统**

Invana 在单一受治理的知识图谱上提供决策智能：接入数据源、建模本体，并让人员和 agent 在同一套规则下工作。核心机制包括：按 Worlds 限定模型与类型可见范围、Guardrails 字段脱敏、助手只提案权写操作由人批准、本体编辑器支持 LinkML/OWL/SHACL/RDF 导入导出与一致性修复、每次 LLM/工具调用全链路追踪并输出 OpenTelemetry。支持 Neo4j、Memgraph、ArcadeDB、JanusGraph、TinkerGraph 五种图数据库连接器。目前处于 beta，无正式发布版，需从源码以 Docker Compose 运行。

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

- 助手只提案不直写，每个步骤需人工接受
- 五种图数据库连接器，查询计划可编译为 Cypher 或 Gremlin
- LLM 调用、工具调用与查询全量追踪，支持 OpenTelemetry
- 自然语言提问生成最多 12 个实时查询面板的看板

## 适用场景

- 为团队和 AI agent 建立统一治理的知识图谱访问层
- 对企业数据做本体建模并检测数据漂移
- 追踪审计 agent 会话中每次 LLM 与工具调用的用量

## 场景标签

`知识图谱` `LLM 可观测性` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The ontology-governed operating system for humans and AI agents.**
> L44: - **Every LLM call, tool call and query is traced**
> L54: |REST API|Every Studio action, with OpenAPI at <http://localhost:8200/api/docs>|✅|

## 星数曲线

```mermaid
xychart-beta
    title "invana/invana 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 182 --> 184
    line [183, 183]
```

2026-12-03 183 → 2026-12-08 183（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `27a4ef927460` · [字段定义](../../DATASET.md)*
