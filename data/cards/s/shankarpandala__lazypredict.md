# shankarpandala/lazypredict

⭐ 3,358 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/shankarpandala/lazypredict) · 个人维护

**为数据科学者批量跑数十个模型并汇总指标的 AutoML 库**

Python 库，一次调用即可批量训练 40+ 机器学习模型并输出排序的性能指标表，无需手动调参。覆盖分类（LazyClassifier）、回归（LazyRegressor）与时间序列预测（LazyForecaster，含 20+ 统计/ML/深度学习/预训练模型），支持分类特征编码策略、每模型超时、交叉验证、自定义指标、MLflow 实验追踪与可选 GPU 后端。通过 pip/conda 安装，增强功能（XGBoost、时间序列、深度学习等）以 pip extras 形式按需安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次调用批量训练 40+ 分类/回归模型并输出指标排行
- LazyForecaster 提供 20+ 预测模型，含季节周期自动检测（ACF）
- 多种分类编码策略与 MLflow 集成实验追踪
- use_gpu 开关启用 XGBoost/LightGBM/CatBoost/cuML 等 GPU 后端

## 适用场景

- 快速基线比较：看哪类模型适合我的数据集
- 时间序列预测任务的批量模型基准测试
- 实验中用 MLflow 追踪各模型表现

## 场景标签

 · 领域:机器学习/AutoML

## 证据(README 行号)

> L10: Lazy Predict helps build a lot of basic models without much code and helps understand which models work better with
> L17: - Automatic model selection for classification, regression, and **time series forecasting**

## 星数曲线

```mermaid
xychart-beta
    title "shankarpandala/lazypredict 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 3352 --> 3359
    line [3353, 3354, 3353, 3354, 3355, 3356, 3357, 3358, 3357, 3358, 3358]
```

2026-11-25 3,353 → 2026-12-24 3,358（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `671f6a651a02` · [字段定义](../../DATASET.md)*
