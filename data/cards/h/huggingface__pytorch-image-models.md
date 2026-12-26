# huggingface/pytorch-image-models

⭐ 37,369 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/pytorch-image-models) · [官网](https://huggingface.co/docs/timm) · 组织维护

**PyTorch 图像编码器/骨干网络集合库，含训练与推理脚本**

PyTorch Image Models（timm）是 PyTorch 图像编码器/骨干网络库，收录 ResNet、EfficientNet、ViT、Swin、ConvNeXt 等多类模型，提供预训练权重加载、train/eval/inference/export 脚本，支持分布式训练、多标签分类、ONNX 导出与 Hugging Face Hub 权重下载。近版本更新包括多标签训练评估、WSD 学习率调度器、超参 sweep 脚本、多种优化器改进与安全修复。面向需要图像分类/特征提取模型的开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 10,193 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)

## 能力要点

- 提供多系列图像模型实现与预训练权重（timm Hub）
- train.py/validate.py/inference.py 等训练评估推理导出脚本
- 支持多标签分类（BCE/ASL 损失、mAP/F1 评估）与 --task multilabel
- 全模型支持 forward_intermediates() 与 prune_intermediate_layers()

## 适用场景

- 为图像分类任务挑选并加载预训练骨干网络
- 在 ImageNet 等数据集上做分布式训练与超参搜索
- 把训练好的模型导出为 ONNX 部署
- 作为下游检测/分割模型的 backbone 提供特征

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: # PyTorch Image Models
> L44: * `forward_intermediates()` and `prune_intermediate_layers()` are now supported by every model. Newly added for CSP
> L84: * Multi-label classification support

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/pytorch-image-models 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 37308 --> 37374
    line [37313, 37315, 37317, 37315, 37317, 37321, 37322, 37325, 37324, 37328, 37335, 37343, 37348, 37351, 37353, 37354, 37358, 37361, 37363, 37361, 37362, 37367, 37368, 37367, 37366, 37369]
```

2026-11-27 37,313 → 2026-12-26 37,369（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b1997067eb91` · [字段定义](../../DATASET.md)*
