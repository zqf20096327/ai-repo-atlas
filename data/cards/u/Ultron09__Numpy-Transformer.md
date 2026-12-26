# Ultron09/Numpy-Transformer

⭐ 11 · Python · 推送 2026-10-13 · [GitHub](https://github.com/Ultron09/Numpy-Transformer) · [官网](https://docs.airbornehrs.in/) · 个人维护

**纯 NumPy 从零实现 GPT 的教学项目**

仅用 NumPy 从零实现 GPT 的教学项目，覆盖 token/位置嵌入、多头注意力、LayerNorm、残差连接、手写反向传播与自定义 Adam 优化器，附公式推导与注释代码。提供交互式生成 CLI、单元测试（梯度检查、GQA、KV-cache、量化）、性能基准与训练脚本，并含 LoRA、稀疏 MoE、投机解码、对比解码等扩展模块实现。默认数据为莎士比亚文本，CPU 训练 10-30 分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅依赖 NumPy，无 PyTorch/TensorFlow，手写反向传播
- 交互式流式自回归文本生成 CLI
- 含 LoRA、稀疏 MoE、投机解码、对比解码等模块实现
- 提供梯度检查测试与 FLOPs/延迟基准脚本

## 适用场景

- 从数学原理理解 transformer 各组件的实现细节
- 在小数据集（如莎士比亚文本）上体验完整训练与生成流程
- 作为参考实现去改写 BERT、ViT 等变体
- 在此基础上动手实验 LoRA、MoE 等扩展模块

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A complete educational implementation of GPT (Generative Pre-trained Transformer) using **only NumPy**. This project
> L11: This project is designed for **learning and understanding** transformer architectures from first principles. Every 
> L126: Experience real-time streaming autoregressive text generation:

## 星数曲线

```mermaid
xychart-beta
    title "Ultron09/Numpy-Transformer 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-23 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e7c6876b682c` · [字段定义](../../DATASET.md)*
