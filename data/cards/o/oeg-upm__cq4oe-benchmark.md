# oeg-upm/cq4oe-benchmark

⭐ 11 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/oeg-upm/cq4oe-benchmark) · [官网](https://w3id.org/cq4oe/leaderboard) · 组织维护

**从能力问题评估 LLM 本体生成方法的基准**

面向本体工程（OE）社区的评测基准：基于六部由领域专家标注、与能力问题（CQ）逐一对应的本体（Wine/VGO/SWO/AWO/ODRL/Water，覆盖三个规模档），评估 LLM 本体生成方法。包含两个任务：CQ2Term（从 CQ 抽取所需类与属性）与 CQ2Onto（从 CQ 集生成完整 OWL 本体）。标注流程为四阶段管线（核心术语选择、CQ 过滤标注、CQ 增补、金标准构建），每项决策由三人独立评审（≥2/3 同意）。提供评测脚本与任务-维度-指标体系，金标准与标注数据集发布于 HuggingFace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个评测任务：CQ2Term（术语级）与 CQ2Onto（全本体级）
- 六部专家标注本体，每个类/属性/公理均溯源到 CQ
- 四阶段标注管线，三人独立评审、≥2/3 同意协议
- 评测维度覆盖术语匹配、属性特征、三元组、公理与层次闭包（HermiT 推理器）

## 适用场景

- 用自有 CQ 生成基线对比评测本体生成方法
- 为本体生成研究贡献结果并纳入排行榜
- 为本体工程新增领域时参照其标注管线与指南

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: This repository contains a benchmark for assessing the performance of different LLM-based ontology generation method
> L140: The benchmark is organized as **tasks** → **dimensions** → **metrics**. A task is an evaluation track (CQ2Onto, CQ
> L188: This work was supported by the grant SOEL: Supporting Ontology Engineering with Large Language Models PID2023-1527

## 星数曲线

```mermaid
xychart-beta
    title "oeg-upm/cq4oe-benchmark 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-18 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6d523d7c4524` · [字段定义](../../DATASET.md)*
