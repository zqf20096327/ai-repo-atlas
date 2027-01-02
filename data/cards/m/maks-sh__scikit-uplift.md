# maks-sh/scikit-uplift

⭐ 824 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/maks-sh/scikit-uplift) · [官网](https://www.uplift-modeling.com) · 组织维护 · 中文 README

**scikit-learn 风格的 Python uplift 建模库**

scikit-uplift (sklift) 是做 uplift 建模的 Python 包：估计处理（如营销触达）对个体行为的因果效应，识别行为最可能因营销活动而改变的客户。提供 S/T/X/R/DR-learner、类转换等模型实现、uplift@k/Qini 等 评估指标与可视化工具，兼容 scikit-learn 的 fit/predict 接口并可构建 pipeline 与交叉验证。附带 9 个 uplift 数据集与 RetailHero 教程；要求 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 scikit-learn fit/predict 接口的 S/T/X/R/DR-learner 与类转换实现
- uplift@k、Qini 曲线、uplift AUC、weighted_average_uplift 等评估指标与可视化
- 提供 make_uplift_classification 及 9 个 uplift 数据集
- 支持构建 scikit-learn pipeline 并交叉验证比较 uplift 模型

## 适用场景

- 找出营销活动中行为最可能因触达而改变的客户群体
- 流失模型结合 uplift 模型决定对哪些客户提供挽留优惠
- 单客成本高时将预算集中投放到排名靠前的小部分客户
- uplift 研究中用自带数据集做方法基准比较

## 场景标签

 · 领域:机器学习/因果推断

## 证据(README 行号)

> L33: **scikit-uplift (sklift)** is a Python package for uplift modeling, with fast model implementations, evaluation met
> L35: Uplift modeling estimates the causal effect of a treatment, helping identify customers whose behavior is most likel

## 星数曲线

```mermaid
xychart-beta
    title "maks-sh/scikit-uplift 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 819 --> 826
    line [821, 820, 821, 823, 825, 824, 824]
```

2026-12-05 821 → 2027-01-02 824（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a9eeab569d66` · [字段定义](../../DATASET.md)*
