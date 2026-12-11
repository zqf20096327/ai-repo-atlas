# lechmazur/debate

⭐ 39 · 推送 2026-11-18 · [GitHub](https://github.com/lechmazur/debate) · 个人维护

**LLM 对抗式多轮辩论质量基准与 Bradley-Terry 排名榜**

衡量大模型在对抗性多轮辩论中的表现的基准：每场对阵在同一动议上正反方互换各跑一次，由三家不同模型家族的评委团判定胜负与分差，用 Bradley-Terry 评分构建排行榜。当前快照覆盖 72 个模型版本、5,464 组对阵（10,928 场辩论）、683 个辩题，并发布价格-性能对比、评委一致性（65.8%）与模型自评偏倚研究。面向需要比较模型辩论/推理能力的研究者与开发者。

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

- 同一动议正反方互换的对阵设计，缓解立场偏倚
- 三模型评委团与 Bradley-Terry 相对评分
- 包含 683 个辩题、10,928 场辩论的排行榜数据
- 价格-性能分析与评委一致性、自评偏倚研究

## 适用场景

- 查看各模型在辩论任务上的相对排名
- 比较模型辩论表现与单场参与成本
- 研究模型作为评委时的一致性与自评偏倚

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This benchmark measures how well large language models perform in adversarial, multi-turn debates across a wide rang
> L5: Each matchup runs twice on the **same motion with sides swapped**. A three-model judge panel decides each debate's w

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/debate 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-12-11"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-12 38 → 2026-12-11 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `274a520fc773` · [字段定义](../../DATASET.md)*
