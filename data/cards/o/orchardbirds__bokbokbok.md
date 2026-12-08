# orchardbirds/bokbokbok

⭐ 39 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/orchardbirds/bokbokbok) · [官网](https://orchardbirds.github.io/bokbokbok/) · 个人维护

**为 XGBoost/LightGBM 提供自定义损失函数与评估指标的 Python 库**

bokbokbok 是一个 Python 包，为 XGBoost 和 LightGBM 提供自定义损失函数与评估指标，可直接接入梯度提升训练流程。内置加权交叉熵、加权 Focal Loss、多分类 Focal Loss、Log Cosh、Huber、Expectile Loss、LINEX、RMSPE、F1、二次加权 Kappa 等实现，发布于 PyPI。适合在二分类、多分类与回归任务中需要非标准损失或指标的建模者使用，文档另行提供。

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

- 提供 Weighted Cross Entropy 与 Weighted Focal Loss
- 提供多分类 Focal Loss 与多分类加权交叉熵
- 提供 Expectile Loss、LINEX、RMSPE 等回归损失
- 提供 F1 score 与 Quadratic Weighted Kappa 指标

## 适用场景

- 训练 XGBoost 时使用加权 Focal Loss 处理不平衡分类
- 为 LightGBM 回归任务接入 Expectile Loss
- 在梯度提升模型评估中使用二次加权 Kappa

## 场景标签

 · 领域:机器学习工具库

## 证据(README 行号)

> L10: **bokbokbok** is a python package that enables you to use Custom Loss Functions and Evaluation Metrics for XGBoost 
> L30: pip install bokbokbok

## 星数曲线

```mermaid
xychart-beta
    title "orchardbirds/bokbokbok 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-08 39 → 2026-12-08 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a8abb3110c70` · [字段定义](../../DATASET.md)*
