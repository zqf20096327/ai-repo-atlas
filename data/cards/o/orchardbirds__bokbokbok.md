# orchardbirds/bokbokbok

⭐ 39 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/orchardbirds/bokbokbok) · [官网](https://orchardbirds.github.io/bokbokbok/) · 个人维护

**为 XGBoost/LightGBM 提供自定义损失函数与评估指标的 Python 库**

bokbokbok 是一个 Python 包，为 XGBoost 和 LightGBM 提供自定义损失函数与评估指标，包括加权交叉熵、加权 Focal Loss（二分类与多分类）、Log Cosh、Expectile、LINEX 损失，以及 RMSPE、F1、Quadratic Weighted Kappa 等评估指标。通过 PyPI 安装，附有独立文档站点，适用于需要在梯度提升框架中使用非标准损失/指标的训练场景。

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

- 提供加权交叉熵与加权 Focal Loss（含多分类版本）
- 提供 Log Cosh、Expectile、LINEX 等回归损失
- 提供 RMSPE、F1 score、Quadratic Weighted Kappa 评估指标
- 同时支持 XGBoost 与 LightGBM

## 适用场景

- 训练 XGBoost/LightGBM 时使用 Focal Loss 处理类别不平衡
- 回归任务中改用 Log Cosh 或 Expectile 损失
- 以 RMSPE 或 QWK 作为评估指标做分类/回归

## 场景标签

 · 领域:机器学习/梯度提升

## 证据(README 行号)

> L10: **bokbokbok** is a python package that enables you to use Custom Loss Functions and Evaluation Metrics for XGBoost 
> L27: pip install bokbokbok

## 星数曲线

```mermaid
xychart-beta
    title "orchardbirds/bokbokbok 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-06 39 → 2026-12-06 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `82673ddaf7c9` · [字段定义](../../DATASET.md)*
