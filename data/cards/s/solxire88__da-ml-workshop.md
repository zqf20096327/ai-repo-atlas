# solxire88/da-ml-workshop

⭐ 3 · HTML · MIT · 推送 2026-12-24 · [GitHub](https://github.com/solxire88/da-ml-workshop) · 个人维护

**教学工作坊：练习数据清洗如何提升退货预测模型**

面向学习者的动手工作坊材料，包含幻灯片（HTML）、跟随练习的 Jupyter notebook 和一份带脏数据的货到付款订单数据集（8,480 行 14 列）。流程为对同一 XGBoost 模型训练两次：先在原始数据上建立基线，再经清洗、探索、特征工程后重训并比较 recall（0.25→0.68）。覆盖 one-hot 编码、train/test 划分、重复与缺失值清理、groupby 探索、类权重处理不平衡目标等主题。MIT 许可，由 Alphabit Club 的 Chementel Naoufel 制作。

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

- 同一模型在清洗前后对比训练，量化数据工作的影响
- 附幻灯片、练习 notebook 与 8,480 行脏数据集
- 覆盖 one-hot 编码、数据泄漏、类权重等主题
- 支持本地运行或 Google Colab

## 适用场景

- 跟着 notebook 练习数据清洗与特征工程
- 机器学习入门教学中演示数据质量对模型的影响
- 自学 recall 指标与不平衡数据的处理方法

## 场景标签

`教程课程` `数据分析` `模型训练` · 领域:效率与自动化

## 证据(README 行号)

> L3: A hands-on workshop for learning how **data work** improves a machine learning model. It comes with a slide deck, a 
> L9: **The idea:** train the same XGBoost model twice, first on the crude data, then again after you have cleaned, explor
> L124: Workshop by **Chementel Naoufel** for the **Alphabit Club**. Released under the MIT License.

## 星数曲线

```mermaid
xychart-beta
    title "solxire88/da-ml-workshop 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `10ca5fe72370` · [字段定义](../../DATASET.md)*
