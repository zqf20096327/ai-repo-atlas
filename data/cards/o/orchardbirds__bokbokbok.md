# orchardbirds/bokbokbok

⭐ 39 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/orchardbirds/bokbokbok) · [官网](https://orchardbirds.github.io/bokbokbok/) · 个人维护

**为 XGBoost 与 LightGBM 提供自定义损失函数与评估指标的 Python 库**

一个 Python 包，为 XGBoost 与 LightGBM 提供可用的自定义损失函数与评估指标，涵盖加权交叉熵、加权/多类 Focal Loss、Huber 系列、Quantile、LINEX 等损失，以及 RMSPE、F1、Quadratic Weighted Kappa 等指标。通过 pip 安装，以库形式集成到现有梯度提升建模流程中，配有在线文档。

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

- 提供 14 种损失函数（Weighted Cross Entropy、Focal Loss 系列、Huber 系列、Quantile 等）
- 提供 RMSPE、RMSLE、F1 score、Quadratic Weighted Kappa 评估指标
- 兼容 XGBoost 与 LightGBM 两个框架
- 通过 pip 安装并有在线文档

## 适用场景

- 在不平衡二分类任务中使用加权交叉熵或 Focal Loss
- 回归任务中采用非对称 Huber 或 Quantile Loss
- 以 F1 或 Quadratic Weighted Kappa 作为训练评估指标

## 场景标签

 · 领域:机器学习/梯度提升工具库

## 证据(README 行号)

> L10: **bokbokbok** is a python package that enables you to use Custom Loss Functions and Evaluation Metrics for XGBoost 
> L33: pip install bokbokbok

## 星数曲线

```mermaid
xychart-beta
    title "orchardbirds/bokbokbok 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-10 39 → 2026-12-09 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `817974ff3035` · [字段定义](../../DATASET.md)*
