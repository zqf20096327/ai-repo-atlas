# lechmazur/debate

⭐ 40 · 推送 2026-12-13 · [GitHub](https://github.com/lechmazur/debate) · 个人维护

**LLM 对抗式多轮辩论基准与 Bradley-Terry 排行榜**

该仓库提供一个 LLM 辩论质量评测基准：同一辩题双方换边各辩一次，由三个不同模型家族组成的评审团判定胜负与分差，并用 Bradley-Terry 方法汇总为排行榜。当前快照包含 78 个模型版本、5,824 场对阵、11,648 场辩论。附价格-性能对比、评审一致性统计（评审对平均一致率 64.5%）以及参赛模型自评与独立评审团差异的自审研究。面向研究者与选型者提供排名与成本数据。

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

- 同辩题换边对阵设计，缓解立场偏差
- 三模型评审团判分，Bradley-Terry 相对评分排行
- 包含每场辩论平均成本的价格-性能分析
- 参赛模型匿名自评与独立评审团的偏差对比研究

## 适用场景

- 查看各模型在对抗式辩论任务上的相对排名
- 按价格-性能比选择适合辩论/论证场景的模型
- 了解模型自评与第三方评审的偏差程度

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This benchmark measures how well large language models perform in adversarial, multi-turn debates across a wide rang
> L5: Each matchup runs twice on the **same motion with sides swapped**. A three-model judge panel decides each debate's w

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/debate 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-18", "2026-12-21"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-22 39 → 2026-12-21 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ffe95c226079` · [字段定义](../../DATASET.md)*
