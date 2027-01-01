# huggingface/pytorch-image-models

⭐ 37,377 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/pytorch-image-models) · [官网](https://huggingface.co/docs/timm) · 组织维护

**为开发者提供 PyTorch 图像编码器集合，覆盖训练、评估与推理导出**

PyTorch 图像模型库（timm）：汇集多种图像编码器/骨干网络（ResNet、EfficientNet、ViT、Swin Transformer、ConvNeXt、MobileNet 等），提供训练、评估、推理与导出脚本及预训练权重。README 以更新日志为主，记录多标签分类支持、优化器与调度器（如 WSD）、超参数扫参工具 sweep.py、中间层特征输出全模型覆盖、安全修复等内容。面向需要图像模型训练与部署的开发者和科研人员。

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

- 汇集多种 PyTorch 图像编码器/骨干网络与预训练权重
- 提供训练、评估、推理、导出脚本，含分布式训练与超参扫参工具 sweep.py
- 所有模型支持 forward_intermediates() 与 prune_intermediate_layers()
- 支持多标签分类任务（--task multilabel，BCE 训练，mAP/F1 评估）

## 适用场景

- 训练自定义图像分类模型
- 加载预训练骨干网络做特征提取或微调
- 将模型导出为 ONNX 部署
- 在多 GPU 上进行大规模超参数搜索

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: # PyTorch Image Models
> L49: * `forward_intermediates()` and `prune_intermediate_layers()` are now supported by every model. Newly added for CSP
> L90:  * Add `--task multilabel` to `train.py` / `validate.py`, trained with BCE (`MultiLabelClassificationTask`). See th

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/pytorch-image-models 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 37311 --> 37383
    line [37317, 37321, 37322, 37325, 37324, 37328, 37335, 37343, 37348, 37351, 37353, 37354, 37358, 37361, 37363, 37361, 37362, 37367, 37368, 37367, 37366, 37369, 37368, 37372, 37377]
```

2026-12-02 37,317 → 2027-01-01 37,377（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e55ffeb11d21` · [字段定义](../../DATASET.md)*
