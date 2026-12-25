# wilhelm-lab/dlomix

⭐ 46 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wilhelm-lab/dlomix) · [官网](https://dlomix.readthedocs.io/) · 组织维护

**蛋白质组学深度学习框架：肽段性质预测的模型库**

DLOmix 是面向蛋白质组学研究的 Python 深度学习框架，提供 TensorFlow/Keras 与 PyTorch 双后端支持，通过 DLOMIX_BACKEND 环境变量选择。内置保留时间预测、碎片离子强度预测、肽段可检测性、电荷态、碰撞截面等 6 种以上模型架构，模型/数据/损失/指标在两个后端同名可用。数据模块基于 HuggingFace datasets 构建；文档记录了 Apple GPU 上 tensorflow-metal GRU 内核的计算偏差及规避方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TensorFlow/Keras 与 PyTorch 双后端，同名 API 且经核验计算一致
- 内置 Prosit、DeepLC、Ionmob 等 6 种已发表模型的实现
- 数据模块基于 HuggingFace datasets，双后端可用
- 提供 Colab 示例与 FineTunePipeline 微调流程

## 适用场景

- 预测肽段在色谱中的保留时间
- 预测肽段碎片离子强度
- 评估肽段的可检测性与电荷态分布

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L7: **DLOmix** is a Python framework for Deep Learning in Proteomics. DLOmix provides multi-backend support for both **T
> L128: - Retention Time Prediction:
> L131: - Fragment Ion Intensity Prediction:

## 星数曲线

```mermaid
xychart-beta
    title "wilhelm-lab/dlomix 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-13", "2026-12-25"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 46]
```

2026-11-26 44 → 2026-12-25 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c1252361e451` · [字段定义](../../DATASET.md)*
