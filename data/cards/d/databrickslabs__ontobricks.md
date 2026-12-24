# databrickslabs/ontobricks

⭐ 685 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/databrickslabs/ontobricks) · 组织维护

**把 Databricks Unity Catalog 表构建成知识图谱并经 MCP 暴露给 AI agent**

部署为 Databricks App 的知识图谱构建工具：从 Unity Catalog 读取表与列元数据，经导入元数据→LLM 生成本体→自动生成 SQL 映射→执行物化四步，将 Lakehouse 表转成可探索、可查询的知识图谱。引擎基于 OWL、R2RML、SPARQL 与 SWRL/SHACL 等标准，全部以 Spark SQL 执行，支持 No LLM 严格退出模式（仅保留确定性推理与校验）。提供图形化本体设计器、图谱浏览器、Graph Chat 与 MCP 工具，支持版本化治理与审计。限制：绑定 Databricks 生态（Unity Catalog、SQL Warehouse、Lakebase）。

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

- 四步流水线：导入元数据→LLM 生成本体→自动映射→物化图谱
- 支持 OWL/SWRL 推理、SHACL 数据质量检查与 SPARQL 查询
- 通过 MCP 将领域图谱暴露给 LLM agent
- 提供 No LLM 严格退出模式，确定性推理仍可用

## 适用场景

- 给企业 Lakehouse 数据建立可导航的业务语义知识图谱
- 让 AI agent 通过 MCP 查询受治理的业务语义
- 以可视化画布或自然语言设计与管理本体

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L101: **OntoBricks closes that gap.** It is a Databricks-native app that turns Unity
> L104: it to your favorite LLM. No separate graph platform, no RDF expertise, no
> L141: ### Run a domain without an LLM
> L148: SHACL data-quality checks, remain available while No LLM is selected.

## 星数曲线

```mermaid
xychart-beta
    title "databrickslabs/ontobricks 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 467 --> 701
    line [486, 536, 542, 546, 550, 566, 591, 604, 614, 617, 625, 631, 633, 638, 641, 643, 645, 648, 650, 660, 664, 667, 672, 680, 682, 682]
```

2026-11-25 486 → 2026-12-24 682（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c96c5468fecb` · [字段定义](../../DATASET.md)*
