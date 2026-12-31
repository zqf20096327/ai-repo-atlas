# sktime/skpro

⭐ 351 · Python · BSD-3-Clause · 推送 2026-12-20 · [GitHub](https://github.com/sktime/skpro) · [官网](https://skpro.readthedocs.io/en/latest) · 组织维护

**Python 概率预测库：区间/分位/生存概率回归框架**

skpro 是 sktime 社区维护的 Python 监督式概率预测库，提供 scikit-learn 风格、scikit-base 兼容接口，覆盖表格概率回归（区间、分位数、分布预测）、生存/时间至事件预测、概率预测评估指标（pinball loss、CRPS、经验覆盖率等）以及符号化概率分布对象。通过 bootstrap、conformal 等约简方法可将 scikit-learn 回归器转为概率回归器，支持流水线与组合建模、按概率指标调参，并对接 cyclic-boosting、MAPIE、ngboost 等第三方包。BSD 3-clause 许可，经 PyPI 安装。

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

- 表格概率回归与生存分布预测的统一接口
- 将 scikit-learn 回归器转为概率预测的约简方法（bootstrap/conformal）
- 概率预测评估指标：pinball loss、CRPS、经验覆盖率、生存损失
- pandas 风格接口的符号化概率分布对象

## 适用场景

- 为表格回归任务生成区间和分位数预测
- 做个体级生存曲线与失效时间预测
- 用 CRPS 等指标评估概率预测质量

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L3: `skpro` is a library for supervised probabilistic prediction in python.
> L6: * tabular **supervised regressors for probabilistic prediction** - interval, quantile and distribution predictions
> L9: * **reductions** to turn `scikit-learn` regressors into probabilistic `skpro` regressors, such as bootstrap or confo

## 星数曲线

```mermaid
xychart-beta
    title "sktime/skpro 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 340 --> 352
    line [341, 342, 341, 343, 344, 345, 346, 347, 349, 350, 351]
```

2026-12-02 341 → 2026-12-31 351（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a84331dd74f2` · [字段定义](../../DATASET.md)*
