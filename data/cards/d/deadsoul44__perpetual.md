# deadsoul44/perpetual

⭐ 720 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/deadsoul44/perpetual) · [官网](https://deadsoul44.github.io/perpetual/) · 个人维护

**免调参梯度提升机：单次运行即可训练，供数据科学家使用**

基于 Rust 核心的梯度提升机（GBM），通过 budget 参数替代超参数优化，单次运行即可训练。支持二分类、多分类、回归与排序任务，原生处理类别变量、缺失值与单调约束。内置因果 ML（处理效应估计）、持续学习、原生校准及无需标签的漂移监控，提供特征重要性、PDP 与 SHAP 解释。提供 Python（pip/conda）、Rust（cargo）、R（install.packages）三种绑定，模型可导出为 XGBoost 或 ONNX 格式部署。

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

- budget 参数替代超参数优化，单次运行训练
- Rust 核心，支持 Polars/Arrow 零拷贝，提供 Python 与 R 绑定
- 内置因果 ML、持续学习、原生校准与漂移监控
- 可导出为 XGBoost 或 ONNX 格式

## 适用场景

- 分类/回归/排序建模中省去超参数调优流程
- 监测线上模型的数据漂移与概念漂移
- 导出 ONNX/XGBoost 格式进行生产部署
- 估计处理效应的因果分析任务

## 场景标签

 · 领域:数据科学/机器学习

## 证据(README 行号)

> L19: PerpetualBooster is a gradient boosting machine (GBM) that doesn't need hyperparameter optimization unlike other GB
> L23: - **Hyperparameter-Free Learning:** Achieves optimal accuracy in a single run via a simple `budget` parameter, elim
> L40: |**Python**|`pip install perpetual` `conda install -c conda-forge perpetual`|Python API|`package-python`|PyPI Conda

## 星数曲线

```mermaid
xychart-beta
    title "deadsoul44/perpetual 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 719 --> 722
    line [721, 720, 721, 720, 720]
```

2026-12-10 721 → 2027-01-02 720（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4b680baada56` · [字段定义](../../DATASET.md)*
