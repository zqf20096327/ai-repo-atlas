# intuit/multilift

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/intuit/multilift) · [官网](https://intuit.github.io/multilift/) · 组织维护

**Python 多处理 uplift 建模库：估计并选择每单元最佳处理**

面向因果推断场景的 Python 库，提供 S-Learner 与 T-Learner 元学习器（回归与分类两种形式），支持连续与二值结果；默认以多处理并行为主场景，拟合一次即可为每个单元选择最佳处理。内置 Qini 曲线/AUC、分箱 uplift、逆倾向加权评估，随机探索与策略分配数据分别评估，支持基于 Qini 的超参数随机搜索，并附带已知真实 uplift 的合成数据生成器。基于 scikit-learn 与 LightGBM 构建，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- S-Learner/T-Learner 元学习器，支持连续与二值结果
- 按单元分配最佳处理的策略决策，支持全局/按处理阈值
- Qini 曲线与 AUC 评估，区分 explore/exploit 两类数据
- 含已知真实 uplift 的合成多处理实验数据

## 适用场景

- 营销实验中估计不同优惠对各类客户的 uplift 并决定触达策略
- 对随机化实验数据与策略分配数据分别做效果评估
- 基于 Qini 指标做超参数调优
- 用合成数据学习与验证 uplift 评估指标

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Multi-treatment uplift modeling in Python. `multilift` provides S-Learner and T-Learner
> L23: - **Evaluation** — Qini curves and AUC, binned uplift, inverse-propensity weighting,

## 星数曲线

```mermaid
xychart-beta
    title "intuit/multilift 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f13d6db342e7` · [字段定义](../../DATASET.md)*
