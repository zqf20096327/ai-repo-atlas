# databrickslabs/ontobricks

⭐ 638 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/databrickslabs/ontobricks) · 组织维护

**Databricks 企业用户：把 Unity Catalog 表变成知识图谱并通过 MCP 供 agent 使用**

以 Databricks App 形式部署的应用，将 Unity Catalog 表转化为可探索、可查询的知识图谱。四步流水线：导入元数据、LLM 生成本体（OWL/R2RML）、自动生成 SQL 映射、物化三元组，每一步也可走手动流程。基于 OWL 2 RL、SWRL、SHACL 做推理与校验，支持 Lakebase/Lakehouse/Neo4j 图引擎，并提供版本化治理流程（DRAFT/IN-REVIEW/PUBLISHED）。支持域级 No LLM 严格退出模式，此时确定性推理与校验仍可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 驱动的本体生成与自动映射，输出 W3C R2RML
- OWL 2 RL 推理、SWRL 规则与 SHACL 数据质量校验
- 通过 MCP 将知识图谱发布给 Cursor、Claude Desktop 等 agent，可按域配置发布内容
- 域版本生命周期治理：状态机、单编辑者锁定、追加式审计

## 适用场景

- 把 Lakehouse 里的业务表整理成带语义的知识图谱
- 让企业内 AI agent 通过 MCP 查询有治理的业务语义
- 导入 FIBO、CDISC、HL7 FHIR 等行业标准本体并映射到自有数据
- 在不上 RDF 专业团队的前提下做图谱查询与 cohort 发现

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L87: **OntoBricks closes that gap.** It is a Databricks-native app that turns Unity
> L104: - **Built for the AI era.** Publish any domain to LLM agents over the Model
> L129: Selecting **No LLM** is a strict domain-level opt-out. LLM actions remain

## 星数曲线

```mermaid
xychart-beta
    title "databrickslabs/ontobricks 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 456 --> 654
    line [472, 473, 474, 475, 476, 478, 482, 485, 486, 536, 542, 546, 550, 566, 591, 604, 614, 617, 625, 631, 633, 638, 638]
```

2026-11-12 472 → 2026-12-11 638（+166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `631af739336e` · [字段定义](../../DATASET.md)*
