# DIAGNijmegen/rse-grand-challenge-metrics

⭐ 23 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/DIAGNijmegen/rse-grand-challenge-metrics) · [官网](https://grand-challenge.org) · 组织维护

**医学影像场景下评估机器学习模型的指标库**

面向医学影像任务的评估工具库，以 Python 包形式发布：提供边界框标注的 Jaccard 指数计算、bootstrapped ROC 曲线、检测任务打分，以及混淆矩阵、jaccard、dice、hausdorff 距离、绝对/相对体积差异等指标的高效计算。供在 grand-challenge.org 上构建评估扩展的用户使用，要求 Python 3.11 以上，MIT 许可，附文档站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 边界框 Jaccard 指数与检测任务打分
- bootstrapped ROC 曲线计算
- 混淆矩阵、dice、hausdorff、体积差异等指标的批量计算
- MIT 许可并提供文档站点

## 适用场景

- 为医学影像检测/分割任务计算评估指标
- 在 grand-challenge.org 上构建算法评估扩展
- 生成带 bootstrap 的 ROC 曲线做结果分析

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Grand Challenge Metrics contains useful functions for evaluating machine learning models in the context of medical i
> L24: Grand Challenge Metrics requires Python 3.11 or above, and can be installed from `pip`.

## 星数曲线

```mermaid
xychart-beta
    title "DIAGNijmegen/rse-grand-challenge-metrics 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-21 23 → 2026-12-20 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d7a36232b9bf` · [字段定义](../../DATASET.md)*
