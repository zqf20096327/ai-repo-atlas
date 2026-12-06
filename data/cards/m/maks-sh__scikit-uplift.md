# maks-sh/scikit-uplift

⭐ 821 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/maks-sh/scikit-uplift) · [官网](https://www.uplift-modeling.com) · 组织维护 · 中文 README

**面向数据科学家的 sklearn 风格 uplift 建模 Python 库**

scikit-uplift（sklift）是一个 uplift 建模（增量响应/因果效应建模）Python 包：提供 sklearn 风格的模型实现（SoloModel、ClassTransformation 等）、评估指标（Uplift@k、Qini 系数、AUUC、加权平均 uplift）与可视化工具。支持任何兼容 scikit-learn 的估计器（如 XGBoost/LightGBM/CatBoost），方法可嵌入 sklearn.pipeline 与 sklearn.model_selection。要求 Python 3.11+，从 PyPI 或源码安装；提供 Colab 教程 notebook 与在线文档。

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

- 提供 sklearn 风格 API 的 uplift 模型（SoloModel、ClassTransformation 等）
- 支持任何兼容 scikit-learn 的估计器，可嵌入 sklearn.pipeline
- 内置 AUUC、Qini 系数等评估指标与 qini 曲线可视化
- 兼容 sklearn.model_selection 的指标类

## 适用场景

- 营销活动中筛选只在接受干预后才产生目标行为的用户
- 结合流失模型向易流失客户发放挽留奖励
- 高单价营销场景下圈选小规模高响应人群

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L45: **scikit-uplift (sklift)** is an uplift modeling python package that provides fast sklearn-style models implementat
> L47: Uplift modeling estimates a causal effect of treatment and uses it to effectively target customers that are most li

## 星数曲线

```mermaid
xychart-beta
    title "maks-sh/scikit-uplift 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 820 --> 822
    line [821, 821]
```

2026-12-05 821 → 2026-12-06 821（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ba29ebc25aae` · [字段定义](../../DATASET.md)*
