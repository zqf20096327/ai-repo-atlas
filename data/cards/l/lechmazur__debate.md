# lechmazur/debate

⭐ 42 · 推送 2026-12-22 · [GitHub](https://github.com/lechmazur/debate) · 个人维护

**面向研究者的 LLM 辩论质量对抗式多轮基准与排行榜**

该仓库提供一项测量大语言模型在对抗性多轮辩论中表现的基准：每场对阵中两个模型就同一动议正反方各辩一次（换边对抗），由三个独立评审模型判定胜负与分差，使用 Bradley-Terry 评分汇总为排行榜。内容覆盖 76 个模型版本、5,969 场对阵、683 个话题，附价格-性能对比、评审一致性分析与模型自评偏差研究。README 以结果展示与评测方法说明为主，未见安装运行说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 换边对抗机制：同一动议双方各辩一次，削弱立场偏差
- 三评审独立打分，Bradley-Terry 评分生成排行榜
- 评审一致性分析与模型自评（self-judging）偏差研究
- 辩论成本-性能对比表（每场辩论平均费用）

## 适用场景

- 查看各模型在辩论任务上的评分排名
- 了解评审模型之间的一致性差异
- 比较不同模型单场辩论的成本与表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # LLM Debate Benchmark: Adversarial Multi-Turn Argument Under Opposition
> L3: This benchmark measures how well large language models perform in adversarial, multi-turn debates across a wide rang
> L5: In each matchup, two models debate the **same motion twice, switching sides**. Three judges independently pick a win

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/debate 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-28 39 → 2026-12-27 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2698105e1dad` · [字段定义](../../DATASET.md)*
