# sanand0/llmpricing

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/sanand0/llmpricing) · [官网](https://sanand0.github.io/llmpricing/) · 个人维护

**面向开发者的 LLM 成本与质量对比图表，识别 Pareto 前沿模型**

一个 LLM 定价与质量可视化页面：以代表性 API 输入单价（每百万 token）估算成本，以 LMSYS Leaderboard ELO 分数估算质量，绘制各模型的价格-质量散点图，并按 Pareto 前沿标注绿色（最优）与红色（双差）模型，支持时间滑块观察前沿随时间的演变。数据以 elo.csv 保留 GPT-3 Davinci 等前 Arena 模型的历史价格元数据。定价策略偏向第一方与主流供应商的标准价格，排除促销与 Flex/Batch 阶梯价。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 LMSYS ELO 与 API 输入单价计算 Pareto 前沿模型
- 时间滑块展示模型成本-质量前沿的历史演变
- elo.csv 保留含历史价格与下线日期的前 Arena 模型数据
- 明确的主流供应商定价口径（排除促销/Flex/Batch 价）

## 适用场景

- 选模型前查看哪些模型在成本与质量上同时未被支配
- 查看 LLM 定价随时间下降、质量上升的趋势
- 识别当前价格与质量双差的模型以避免选用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: the ELO score on the LMSYS Leaderboard.
> L16: This chart shows the cost and quality of each LLM.
> L18: Some LLMs are "pareto optimal", i.e. there is no LLM better in both cost and quality.

## 星数曲线

```mermaid
xychart-beta
    title "sanand0/llmpricing 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b34c4b1e1253` · [字段定义](../../DATASET.md)*
