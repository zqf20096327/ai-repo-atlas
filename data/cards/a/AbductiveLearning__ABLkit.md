# AbductiveLearning/ABLkit

⭐ 104 · Python · NOASSERTION · 推送 2026-10-25 · [GitHub](https://github.com/AbductiveLearning/ABLkit) · [官网](https://ablkit.readthedocs.io/) · 组织维护

**给研究者的机器学习+逻辑推理（ABL）Python 工具包**

ABLkit 是实现 Abductive Learning（归纳学习）范式的 Python 工具包，该范式在统一框架中结合机器学习与逻辑推理，适用于数据与领域知识都存在的任务。学习端支持任意 scikit-learn 风格基模型或 PyTorch 神经网络（经 BasicNN 封装），推理端通过自定义知识库子类与 Reasoner 执行演绎推理并桥接两者。内置 SymbolAccuracy、ReasoningMetric 评估指标，附带 MNIST Addition、HWF 等多个示例。使用 Prolog 知识库时需另装 SWI-Prolog（可选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 scikit-learn 风格模型与 PyTorch 神经网络两种学习端
- 知识库子类（KBBase）+ Reasoner 实现推理端与归纳推理桥接
- 内置 SymbolAccuracy 与 ReasoningMetric 两类评估指标
- 提供 PyPI 安装、源码安装与文档站

## 适用场景

- 在同时拥有数据与逻辑领域知识的任务上训练 ABL 模型（如手写数字加法）
- 比较多种归纳学习变体与神经符号方法的实验
- 快速搭建带知识库约束的机器学习原型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **ABLkit** is an efficient Python toolkit for **Abductive Learning (ABL)**. ABL is a novel paradigm that integrates 
> L17: ABLkit encapsulates advanced ABL techniques, providing users with an efficient and convenient toolkit to develop du

## 星数曲线

```mermaid
xychart-beta
    title "AbductiveLearning/ABLkit 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-23", "2026-12-26"]
    y-axis "stars" 101 --> 105
    line [102, 103, 104, 104]
```

2026-11-27 102 → 2026-12-26 104（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d086b159ef4f` · [字段定义](../../DATASET.md)*
