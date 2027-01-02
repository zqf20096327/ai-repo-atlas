# huggingface/pytorch-image-models

⭐ 37,382 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/huggingface/pytorch-image-models) · [官网](https://huggingface.co/docs/timm) · 组织维护

**PyTorch 图像分类模型库：提供大量图像编码器与预训练权重**

timm（PyTorch Image Models）是图像编码器/骨干网络集合，收录 ResNet、EfficientNet、ViT、Swin、ConvNeXt、MobileNet 等多族模型，附带训练、验证、推理与导出脚本（ONNX 导出）及 ImageNet 预训练权重。README 更新日志显示其支持多标签分类训练、多种损失函数与 LR 调度器、超参搜索脚本 sweep.py、分布式训练与 checkpoint 恢复，并按版本持续修复模型层与数据加载问题。面向需要在 PyTorch 中训练或推理图像模型的开发者。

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

- 覆盖 ResNet/EfficientNet/ViT/Swin/ConvNeXt/MobileNet 等多族图像骨干网络与预训练权重
- 提供 train/validate/inference/export 脚本，支持 ONNX 导出与 Hugging Face 权重保存
- 支持多标签分类训练（BCE/ASL 损失、mAP/F1 评估）
- sweep.py 提供网格/随机超参搜索并可在多 GPU 池上运行

## 适用场景

- 在 PyTorch 项目中加载预训练图像骨干做特征提取或微调
- 训练 ImageNet 图像分类模型并做分布式训练
- 导出 ONNX 模型用于部署推理

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: # PyTorch Image Models
> L67: * `forward_intermediates()` and `prune_intermediate_layers()` are now supported by every model. Newly added for CSP
> L107: * Multi-label classification support

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/pytorch-image-models 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37316 --> 37382
    line [37321, 37322, 37325, 37324, 37328, 37335, 37343, 37348, 37351, 37353, 37354, 37358, 37361, 37363, 37361, 37362, 37367, 37368, 37367, 37366, 37369, 37368, 37372, 37377, 37377]
```

2026-12-03 37,321 → 2027-01-02 37,377（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1aebedb7a55f` · [字段定义](../../DATASET.md)*
