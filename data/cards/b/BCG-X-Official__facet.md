# BCG-X-Official/facet

⭐ 533 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/BCG-X-Official/facet) · [官网](https://bcg-x-official.github.io/facet) · 组织维护

**监督学习模型的可解释性分析库：特征依赖量化与模型仿真**

FACET 是面向监督机器学习模型的可解释性 Python 库，包含三部分：模型检查（新算法量化特征间依赖与交互，提供 Synergy/Redundancy 全局指标，补充 SHAP 的观测级解释）、模型仿真（基于模型做虚拟实验并用 stationary/stratified bootstrap 量化不确定性）、以及扩展 scikit-learn 管线的工作流（配套 sklearndf 增强 pandas 支持）。通过 PyPI 或 conda 安装，以 LearnerSelector 做模型与超参选择，附 diabetes 数据集示例。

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

- 量化特征对之间 Synergy 与 Redundancy 的全局指标
- 基于 bootstrap 的模型仿真（虚拟实验）
- 扩展 scikit-learn 管线，配套 sklearndf
- LearnerSelector 支持多学习器与超参配置比较

## 适用场景

- 分析训练好的模型中哪些特征存在交互或信息冗余
- 为回归/分类任务做超参数与模型选择
- 用模型仿真寻找优化预测结果的特征场景

## 场景标签

 · 领域:机器学习/可解释性工具

## 证据(README 行号)

> L3: FACET is an open source library for human-explainable AI.
> L12: ||inspect||FACET introduces a new algorithm to quantify dependencies and|
> L22: ||sim||FACET’s model simulation algorithms use ML models for|

## 星数曲线

```mermaid
xychart-beta
    title "BCG-X-Official/facet 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 532 --> 534
    line [533, 533]
```

2026-11-21 533 → 2026-12-20 533（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `47f32fd62a08` · [字段定义](../../DATASET.md)*
