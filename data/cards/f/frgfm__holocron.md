# frgfm/holocron

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/frgfm/holocron) · [官网](https://frgfm.github.io/holocron) · 个人维护

**CV 研究者：PyTorch 实现新视觉模型与训练技巧的库**

以 PyTorch 实现近年计算机视觉论文中的模型与训练技巧的 Python 库：涵盖分类骨干（ReXNet、RepVGG、MobileOne、Darknet 系）、检测（YOLOv1/v2/v4）、分割（U-Net 系列）、损失函数（Focal、Dice、PolyLoss、CIoU）、优化器（AdaBelief、AdEMAMix 等），提供预训练分类权重、训练参考脚本、Gradio 演示、FastAPI 部署模板与 Core ML 导出。限制：无已发布的检测预训练权重，YOLOv1/v2 训练行为未变。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 ReXNet/RepVGG/MobileOne/Darknet 系等分类模型与 YOLOv1-v4、U-Net 系列
- 提供 Focal/Dice/PolyLoss/CIoU 等损失函数与 AdaBelief/AdEMAMix 等优化器
- 提供部分 Imagenette/ImageNet-1K 预训练分类权重与训练参考脚本
- 含 Gradio demo、HuggingFace Spaces 在线演示与 FastAPI 部署模板

## 适用场景

- 用预训练权重做图像分类与迁移学习
- 训练目标检测或语义分割模型
- 在 iPhone 上部署离线 OCR（Core ML 导出）
- 尝试 PolyLoss、AdaBelief 等新训练技巧

## 场景标签

`目标检测` `模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L35: Implementations of recent Deep Learning tricks in Computer Vision, easily paired up with your favorite framework an
> L130: - Image Classification: Res2Net (based on the great implementation from Ross Wightman), Darknet-24, Darknet-19, Da
> L131: - Object Detection: YOLOv1, YOLOv2, YOLOv4

## 星数曲线

```mermaid
xychart-beta
    title "frgfm/holocron 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 326 --> 328
    line [327, 327]
```

2026-11-23 327 → 2026-12-22 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `33bd8ab1f2be` · [字段定义](../../DATASET.md)*
