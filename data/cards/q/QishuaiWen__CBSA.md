# QishuaiWen/CBSA

⭐ 37 · Python · MIT · 推送 2026-04-03 · [GitHub](https://github.com/QishuaiWen/CBSA) · 个人维护

**CBSA 可解释高效自注意力的官方 PyTorch 实现，供研究者复现**

NeurIPS 2025 Spotlight 论文 CBSA（Contract-and-Broadcast Self-Attention）的官方 PyTorch 实现仓库，面向需要复现或使用该注意力机制的研究者。提供基于 CBSA 构建的 CBT 模型在 ImageNet-1K 分类与 ADE20K 语义分割上的训练、评估命令与 checkpoint 下载；包含预训练 ViT 适配（finetune）脚本，以及注意力图可视化、零样本分割评估、合成数据实验的 Kaggle Notebook 演示，可视化 demo 支持 timm 的 ViT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CBT-T/S/B/L 四档模型的分类与分割 checkpoint 及训练/评估命令
- CBSA 注意力随序列长度线性扩展（代表点数固定时）
- 注意力图可视化 demo 支持 timm 预训练 ViT
- 提供预训练 ViT 向 CBSA 风格适配的微调脚本

## 适用场景

- 复现论文中的 ImageNet-1K 图像分类实验
- 在 ADE20K 上训练并评估 CBT 语义分割解码器
- 可视化对比 CBSA 与其他注意力的注意力图

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: This repository is the official PyTorch implementation of the paper:
> L9: Our CBSA is an inherently interpretable and efficient self-attention mechanism that offers the following advantages:
> L33: the CBT (Contract-and-Broadcast Transformer) models for image classification are built upon our CBSA and trained on

## 星数曲线

```mermaid
xychart-beta
    title "QishuaiWen/CBSA 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-03 37 → 2026-12-11 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d077d8df67b7` · [字段定义](../../DATASET.md)*
