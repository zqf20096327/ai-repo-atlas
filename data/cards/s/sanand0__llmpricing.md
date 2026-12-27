# sanand0/llmpricing

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/sanand0/llmpricing) · [官网](https://sanand0.github.io/llmpricing/) · 个人维护

**按成本与质量对比 LLM 的帕累托前沿图表**

以每百万 token 的代表性 API 输入价格作为成本估计，以 LMSYS Leaderboard 的 ELO 分数作为质量估计，绘制各 LLM 的成本-质量散点图并标出帕累托前沿（绿色）与帕累托劣势（红色）模型。数据以 elo.csv 形式保留历史模型的价格与截止元数据，带月份滑块查看模型生命周期内的对比。价格仅取一方/主流供应商的稳定定价，排除促销与极低价路由。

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

- 成本（API 输入价/百万 token）与质量（LMSYS ELO）双维度对比
- 识别帕累托最优（无更便宜且更强的模型）与帕累托劣势模型
- 月份滑块展示模型生命周期内的历史对比
- 历史模型（如 GPT-3 Davinci）保留价格元数据、Elo 留空以免混用基准

## 适用场景

- 选型时找出没有更便宜且更强替代的模型
- 查看某历史模型的定价与生命周期元数据
- 了解 LLM 成本与质量随时间的变化趋势

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: A rough estimate of the **cost of an LLM** is a representative API input price per million tokens.
> L12: the ELO score on the LMSYS Leaderboard.
> L16: This chart shows the cost and quality of each LLM.

## 星数曲线

```mermaid
xychart-beta
    title "sanand0/llmpricing 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `17ad96835c4a` · [字段定义](../../DATASET.md)*
