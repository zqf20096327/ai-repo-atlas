# SPFlow/SPFlow

⭐ 314 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/SPFlow/SPFlow) · [官网](https://spflow.github.io) · 组织维护

**构建与推理 Sum-Product Network 的 PyTorch 概率电路库**

SPFlow 是一个基于 PyTorch 的模块化库，用于构建 Sum-Product Networks（SPN）与概率电路并对其进行推理。此类模型支持多项式时间内的精确概率推断，包括边缘分布、条件分布与最可能解释。支持手动构建模型或自动结构学习，学习算法涵盖梯度下降、期望最大化与结构学习；`spflow.zoo` 提供含朴素贝叶斯的现成模型，支持缺失数据与多种分布类型，并通过 PyTorch 获得 GPU 加速。提供可选的 scikit-learn 兼容封装与 notebook 教程。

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

- 精确概率推断：边缘、条件、最可能解释（多项式时间）
- 手动构建与自动结构学习；学习算法含梯度下降与 EM
- spflow.zoo 提供现成模型（含朴素贝叶斯），支持密度估计与分类
- 基于 PyTorch 的 GPU 加速，可选 sklearn 兼容封装

## 适用场景

- 对含缺失数据的数据集做精确概率推断
- 构建或学习概率电路进行密度估计与分类
- 在深度学习工作流中集成可解释的概率模型

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L11: **SPFlow** is a flexible, modular library for building and reasoning with **Sum-Product Networks (SPNs)** and **Pro
> L14: - Exact probabilistic inference: marginals, conditionals, most probable explanations
> L70: - A Naive Bayes model in `spflow.zoo` for density estimation and classification

## 星数曲线

```mermaid
xychart-beta
    title "SPFlow/SPFlow 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-25", "2026-12-10", "2026-12-11"]
    y-axis "stars" 313 --> 316
    line [314, 315, 314, 314]
```

2026-11-12 314 → 2026-12-11 314（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4c15c4146a3a` · [字段定义](../../DATASET.md)*
