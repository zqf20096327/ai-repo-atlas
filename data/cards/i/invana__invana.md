# invana/invana

⭐ 185 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/invana/invana) · [官网](https://invana.io/invana/) · 组织维护

**人与 AI agent 共用的本体治理型知识图谱操作系统**

将多来源数据接入统一知识图谱，提供本体建模编辑器（支持 LinkML/OWL/SHACL/RDF 导入导出与一致性检查）、面向 agent 的字段级访问策略（Hidden/Masked/Readable、用量上限、调用审批与签名的证据包）、自然语言生成实时数据看板，以及 LLM 调用的全链路追踪与用量统计（OpenTelemetry 导出）。通过 Studio Web 界面、REST API、CLI 与 Python SDK 使用。尚无发布版本，需从源码以 Docker Compose 运行。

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

- 每个 agent 字段级访问策略与 LLM 调用前置检查，输出被拒绝原因
- 支持 Neo4j、Memgraph、ArcadeDB、JanusGraph、TinkerGraph 五种图数据库，查询计划编译为 Cypher 或 Gremlin
- 助手以提议方式生成最多 12 面板的实时交互看板，每个数字可溯源
- LLM/工具/查询调用全链路 tracing 与按人/连接/模型的用量统计

## 适用场景

- 在统一知识图谱上让团队与 AI agent 在同一套治理规则下协作
- 对 agent 的 LLM 调用做字段脱敏、额度限制与活动审计
- 用自然语言生成可追溯的实时 BI 看板

## 场景标签

`知识图谱` `LLM 可观测性` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: Decision intelligence on one governed knowledge graph: connect your sources, model them, and let people and agents
> L16: ### Governed AI access 🟡
> L58: - **Every LLM call, tool call and query is traced**

## 星数曲线

```mermaid
xychart-beta
    title "invana/invana 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 182 --> 186
    line [183, 184, 185, 185]
```

2026-12-03 183 → 2026-12-31 185（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2f039ea82ed1` · [字段定义](../../DATASET.md)*
