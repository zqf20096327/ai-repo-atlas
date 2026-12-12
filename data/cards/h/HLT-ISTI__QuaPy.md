# HLT-ISTI/QuaPy

⭐ 73 · Python · BSD-3-Clause · 推送 2026-12-05 · [GitHub](https://github.com/HLT-ISTI/QuaPy) · 组织维护

**Python 量化估计框架：估计测试集类 prevalence**

QuaPy 是面向量化学习（supervised prevalence estimation）的开源 Python 框架，围绕数据样本概念实现量化工作流的核心环节：基线与进阶量化方法、面向量化的模型选择、评估指标与评估协议，并提供常用数据集与结果可视化工具。通过 pip 安装，依赖 scikit-learn、numpy、scipy 等；QuaNet 方法需 pytorch。适合从事量化方法研究与实验的科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现多种量化方法（Classify-&-Count 变体、EM、HDy、QuaNet、集成方法等）
- 支持采样生成评估协议（APP、NPP 等）与常用量化评估指标
- 内置多类数据集：UCI、Twitter 情感量化、LeQua 竞赛任务、图像/文本预生成嵌入
- 基于 bootstrap 与贝叶斯方法的不确定性量化支持

## 适用场景

- 在先验概率偏移场景下估计测试集的类 prevalence
- 复现或对比量化方法并使用标准化评估协议
- 使用 LeQua 竞赛数据集开展量化实验
- 对量化结果做置信区间等不确定性分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: QuaPy is an open source framework for quantification (a.k.a. supervised prevalence estimation, or learning to quanti
> L63: * Implementation of many popular quantification methods (Classify-&-Count and its variants, Expectation Maximizatio

## 星数曲线

```mermaid
xychart-beta
    title "HLT-ISTI/QuaPy 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-11-13 73 → 2026-12-12 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b81a46ded2e2` · [字段定义](../../DATASET.md)*
