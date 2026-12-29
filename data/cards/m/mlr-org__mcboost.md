# mlr-org/mcboost

⭐ 33 · R · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/mlr-org/mcboost) · 组织维护

**R 包：对 ML 模型预测做多校准 Boosting 后处理**

mcboost 是 mlr-org 生态中的 R 包，实现 Multi-Calibration Boosting（Hebert-Johnson et al. 2018; Kim et al. 2019），对已有机器学习模型的预测进行多校准/多精度的后处理，面向算法拟合过程中引入偏差（如欠拟合少数群体）的场景。使用需提供初始预测模型、可自定义的审计算法和带标签的审计数据集三部分；默认实现 Multi-Accuracy，可通过超参数切换为多校准，内部使用 mlr3 与 mlr3learners，并可作为 mlr3pipelines 的 PipeOp 接入端到端流水线。Lifecycle 标记为 experimental。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对已有预测模型做多校准/多精度 Boosting 后处理
- 审计算法可自定义，提供 SubpopAuditorFitter、TreeAuditorFitter 等选择
- 可作为 mlr3pipelines 的 PipeOp 嵌入端到端流水线
- 提供 CRAN 安装与 GitHub 开发版安装

## 适用场景

- 修正对少数群体欠拟合的分类模型预测校准
- 在 mlr3 流水线中加入公平性后处理步骤
- 按论文方法复现多校准/多精度实验

## 场景标签

 · 领域:机器学习/公平性与负责任AI

## 证据(README 行号)

> L12: **mcboost** implements Multi-Calibration Boosting (Hebert-Johnson et al., 2018; Kim et al., 2019) for the multi-cal
> L34: Post-processing with `mcboost` needs three components. We start with an initial prediction model (1) and an auditin

## 星数曲线

```mermaid
xychart-beta
    title "mlr-org/mcboost 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-27 33 → 2026-12-29 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `563c4379ca45` · [字段定义](../../DATASET.md)*
