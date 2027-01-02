# sktime/skpro

⭐ 351 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/sktime/skpro) · [官网](https://skpro.readthedocs.io/en/latest) · 组织维护

**面向数据科学家的 Python 概率预测库：区间、分位数、生存预测**

skpro 是 Python 中的监督式概率预测库，提供 scikit-learn 风格、scikit-base 兼容的接口，覆盖表格概率回归（区间/分位数/分布预测）、生存分析与概率分布对象。包含评估概率预测的指标（pinball loss、CRPS、生存损失）、将 scikit-learn 回归器转为概率回归器的 reduction 方法（bootstrap/conformal）、管道与组合模型构建及调参。由 sktime 社区维护，与 scikit-learn 和 sktime 互操作，并接口 cyclic-boosting、MAPIE、ngboost 等第三方包。通过 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 表格概率回归：区间、分位数与分布预测
- 生存分析：实例级个体生存分布预测
- 概率预测评估指标（pinball loss、CRPS、生存损失）
- 将 scikit-learn 回归器经 bootstrap/conformal 等转为概率回归器

## 适用场景

- 需要给出预测区间而非单点预测的回归任务
- 时间到事件/生存概率建模与失败预测
- 用 CRPS 等指标评估概率预测质量
- 组合 sktime/sklearn 组件构建概率预测管道

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L3: `skpro` is a library for supervised probabilistic prediction in python.
> L6: * tabular **supervised regressors for probabilistic prediction** - interval, quantile and distribution predictions
> L54: Our objective is to enhance the interoperability and usability of the AI model ecosystem:

## 星数曲线

```mermaid
xychart-beta
    title "sktime/skpro 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 340 --> 352
    line [342, 341, 343, 344, 345, 346, 347, 349, 350, 351, 351]
```

2026-12-04 342 → 2027-01-02 351（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `29666ce47eb5` · [字段定义](../../DATASET.md)*
