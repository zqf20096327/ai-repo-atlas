# databrickslabs/ontobricks

⭐ 696 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/databrickslabs/ontobricks) · 组织维护

**给 Databricks 用户把数据表构建成知识图谱并经 MCP 暴露给 AI agent**

以 Databricks App 形式部署的应用，将 Unity Catalog 表转换为可查询的知识图谱：从元数据导入、本体生成、SQL 映射到图物化，提供向导式与手工两条路径；基于 W3C OWL、JSON-LD、R2RML、SPARQL、SHACL 标准，执行时编译为 Spark SQL。LLM 用于本体设计与映射生成，经 AI Gateway/Model Serving 调用；同时提供 No LLM 模式，确定性推理与校验仍可用。支持版本化生命周期、图后端可插拔（Delta/Lakebase/Neo4j），并通过 MCP 工具向 agent 暴露本体与查询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 驱动的本体生成与 SQL 映射（Auto-Map），编译为 R2RML
- OWL 2 RL 推理、SHACL 校验、IF-THEN/SPARQL 业务规则以 SQL 执行
- 通过 MCP 工具向 LLM agent 暴露本体设计与图查询
- 可插拔图后端：Delta、Lakebase、Neo4j

## 适用场景

- 把 Lakehouse 数据表建模为知识图谱并可视化探索
- 让 AI agent 经 MCP 读取受治理的业务语义
- 对图做社区发现、模式检测与 what-if 场景模拟
- 导入 FIBO/CDISC/HL7 FHIR 等行业标准本体并映射到自有数据

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L58: **OntoBricks closes that gap.** It is a Databricks-native app that turns Unity
> L106: ### Run a context without an LLM
> L113: checks, remain available while No LLM is selected.

## 星数曲线

```mermaid
xychart-beta
    title "databrickslabs/ontobricks 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 581 --> 706
    line [591, 604, 614, 617, 625, 631, 633, 638, 641, 643, 645, 648, 650, 660, 664, 667, 672, 680, 682, 685, 687, 690, 691, 696, 696]
```

2026-12-02 591 → 2026-12-31 696（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `efe75378dd34` · [字段定义](../../DATASET.md)*
