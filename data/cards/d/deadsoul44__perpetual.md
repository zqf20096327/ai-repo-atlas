# deadsoul44/perpetual

⭐ 721 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/deadsoul44/perpetual) · [官网](https://perpetual-ml.github.io/perpetual) · 个人维护

**无需调参的梯度提升库：以 budget 参数单次训练获得预测模型**

PerpetualBooster 是一个梯度提升机（GBM）实现，通过 `budget` 参数替代超参数优化，单次运行完成训练。核心用 Rust 编写，提供 Python、R 绑定与 Rust crate。支持二分类、多分类、回归与排序任务，原生处理类别变量、缺失值分裂、单调与特征交互约束，内置因果 ML、持续学习、漂移监测、校准与 SHAP 可解释性。模型可导出为 XGBoost 或 ONNX 格式；pandas/polars/scikit-learn/xgboost/onnxruntime 为可选依赖。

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

- budget 参数替代超参数优化，单次运行完成训练
- Rust 核心，支持 Polars/Arrow 零拷贝数据与 Python/R 绑定
- 内置因果 ML、漂移监测、持续学习与原生校准
- 可导出 XGBoost 与 ONNX 格式

## 适用场景

- 不调超参快速训练分类/回归/排序模型
- 监测线上数据漂移与概念漂移
- 对模型预测做校准与 SHAP 解释
- 以 ONNX/XGBoost 格式部署模型

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L19: PerpetualBooster is a gradient boosting machine (GBM) that doesn't need hyperparameter optimization unlike other GB
> L25: - **Comprehensive Objectives:** Fully supports Classification (Binary & Multi-class), Regression, and Ranking tasks

## 星数曲线

```mermaid
xychart-beta
    title "deadsoul44/perpetual 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 720 --> 722
    line [721, 721]
```

2026-12-10 721 → 2026-12-12 721（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `81b54c1a7307` · [字段定义](../../DATASET.md)*
