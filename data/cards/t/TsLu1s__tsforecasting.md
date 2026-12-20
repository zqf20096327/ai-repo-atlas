# TsLu1s/tsforecasting

⭐ 31 · Python · MIT · 推送 2026-11-15 · [GitHub](https://github.com/TsLu1s/tsforecasting) · 个人维护

**时间序列预测自动化框架：多模型评估、选优并输出预测区间**

TSForecasting 是一个 Python 库，把时间序列预测流程组织为预处理、扩展窗口评估、模型选择、预测四个阶段：将序列转为滞后特征监督表，在无泄漏的扩展窗口上评估 RandomForest、XGBoost、CatBoost、AutoGluon 等回归模型，按 MAE/MAPE/MSE 汇总排行榜并选优，最终用最优模型生成多步预测。支持 80%-99% 四档覆盖水平的预测区间（ensemble/quantile/conformal/gaussian 四法），可通过 ModelRegistry 注册 scikit-learn 风格的自定义模型。通过 PyPI 安装，要求 Python 3.10+。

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

- 四阶段 pipeline：预处理、无泄漏扩展窗口评估、模型选择、预测
- 四种预测区间估计方法（ensemble/quantile/conformal/gaussian）与四档覆盖水平
- ModelRegistry 支持注册任意 scikit-learn 风格 fit/predict 模型
- history() 返回跨窗口与 horizon 的详细性能指标

## 适用场景

- 对表格化时间序列数据自动训练并挑选最优预测模型
- 为预测结果生成带置信区间的多步预报
- 在扩展窗口上做无前视泄漏的模型评估对比

## 场景标签

 · 领域:数据科学/时间序列预测

## 证据(README 行号)

> L12: The `TSForecasting` project offers a comprehensive and integrated pipeline designed to Automate Time Series Forecas
> L14: The architecture design includes five main sections: data preprocessing, feature engineering, hyperparameter optimi

## 星数曲线

```mermaid
xychart-beta
    title "TsLu1s/tsforecasting 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-21 31 → 2026-12-20 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `56800ca329e4` · [字段定义](../../DATASET.md)*
