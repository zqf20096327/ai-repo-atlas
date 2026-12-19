# NikolasMarkou/dl_techniques

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NikolasMarkou/dl_techniques) · 组织维护

**面向研究者/工程师的 Keras 深度学习组件库：模型、层、损失一站式**

基于 Keras/TensorFlow 的深度学习组件库，由 Electi Consulting 发起并赞助。内容分为五大板块：102 个叶子包的模型实现（语言模型、视觉/多模态、CNN、时序、生成模型、图神经网络等）、约 375 个高级层模块（注意力、归一化、FFN、MoE）、模型分析套件（ModelAnalyzer、WeightWatcher 谱分析、可视化）、56 个损失模块与 17 个优化器，以及 75 个训练入口脚本与统一配置运行方式 `python -m train`。附 1,779 个模块的测试套件，部分移植实现与参考实现做数值对齐校验。面向科研与企业工程场景。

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

- 102 个叶子包、12 个家族的模型实现（BERT/Gemma/Qwen/Mamba/CLIP/SAM 等）
- 约 375 个层模块与注册表工厂系统（38 种注意力、27 种激活、22 种 FFN）
- 56 个损失模块，含 AnyLoss 将混淆矩阵指标转为可微损失
- ModelAnalyzer 五维度模型分析与 WeightWatcher 谱分析集成

## 适用场景

- 在 Keras 生态中直接调用最新论文实现的模型架构做研究
- 为不平衡分类任务寻找可微的 F1/MCC 损失函数
- 训练后对模型做权重健康、校准、信息流等诊断分析
- 用统一配置入口训练 NLP/视觉/时序模型

## 场景标签

 · 领域:机器学习/深度学习组件

## 证据(README 行号)

> L15: In the rapidly evolving landscape of AI research, groundbreaking techniques are often scattered across countless re
> L37: - **Pioneering Attention Mechanisms**: Go beyond standard attention with **`DifferentialMultiHeadAttention`**, mode

## 星数曲线

```mermaid
xychart-beta
    title "NikolasMarkou/dl_techniques 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-20 26 → 2026-12-19 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cc8a999f4549` · [字段定义](../../DATASET.md)*
