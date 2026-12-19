# mlr-org/mlr3learners

⭐ 98 · R · LGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/mlr-org/mlr3learners) · [官网](https://mlr3learners.mlr-org.com) · 组织维护

**为 mlr3 提供常用分类与回归学习器的 R 扩展包**

mlr-org 团队维护的 R 包，为 mlr3 机器学习框架接入基础学习器：提供 12 个分类学习器（glmnet、kknn、LDA/QDA、朴素贝叶斯、ranger 随机森林、SVM、xgboost 等）和 9 个回归学习器（含 Kriging、线性回归等）。通过 install.packages 从 CRAN 安装，可选 dependencies=TRUE 一并安装学习器所依赖的包。更多学习器及 TabPFN/TabFM 等表格基础模型收录在 mlr3extralearners 包中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 12 个分类学习器与 9 个回归学习器
- 通过统一 ID 接口对接 glmnet/ranger/xgboost/e1071 等底层包
- CRAN 正式发布，另提供开发版安装途径
- 额外学习器与表格基础模型（TabPFN/TabFM）在 mlr3extralearners 中提供

## 适用场景

- 在 mlr3 管线中运行随机森林、SVM、梯度提升等分类模型
- 用统一接口做回归建模与 Kriging 插值
- 为机器学习教学与基准实验准备基础学习器集合

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L10: This package provides essential learners for mlr3, maintained by the mlr-org team.
> L41: |classif.cv_glmnet|Penalized Logistic Regression|glmnet|
> L52: |classif.xgboost|Gradient Boosting|xgboost|

## 星数曲线

```mermaid
xychart-beta
    title "mlr-org/mlr3learners 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-17", "2026-12-19"]
    y-axis "stars" 97 --> 100
    line [98, 99, 98, 98]
```

2026-11-20 98 → 2026-12-19 98（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4cceb08b6328` · [字段定义](../../DATASET.md)*
