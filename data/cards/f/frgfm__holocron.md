# frgfm/holocron

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/frgfm/holocron) · [官网](https://frgfm.github.io/holocron) · 个人维护

**为 PyTorch 开发者提供近期 CV 论文的层/损失/优化器/紧凑模型实现**

一个 PyTorch 计算机视觉组件库，收录来自近期论文的层、损失函数、优化器与紧凑模型：激活函数、Focal/PolyLoss/Dice 等损失、LARS/AdaBelief/AdEMAMix 等优化器，以及 ResNet/ReXNet/RepVGG/YOLO 系列/U-Net 系列等模型。附参考训练脚本（分类/检测/分割/文本识别）、31 个 Imagenette 检查点的延迟基准、Gradio 在线演示、FastAPI REST 模板与 Docker 部署方式。图像分类已有发布检查点，目标检测为实验性，分割未做基准；权重与 timm/torchvision 不互通。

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

- 提供层/损失/优化器/模型四类 PyTorch 组件，含 AdEMAMix、PolyLoss、CIoU
- 分类/检测/分割/文本识别四类参考训练脚本
- 31 个检查点的 CPU/MPS 延迟基准与复现脚本
- Core ML 导出器支持 8-bit 压缩以离线部署 iPhone OCR 模型

## 适用场景

- 在自己的训练循环中加入近期论文的损失函数或优化器
- 微调小型分类器或训练离线运行的 OCR 模型
- 在资源受限设备上部署紧凑视觉模型
- 用参考脚本在公开数据集上训练检测/分割模型

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L39: Holocron is a PyTorch library of computer vision layers, losses, optimizers and compact models from recent papers.
> L147: - Image Classification: Res2Net (based on the great implementation from Ross Wightman), Darknet-24, Darknet-19, Da
> L148: - Object Detection: YOLOv1, YOLOv2, YOLOv4

## 星数曲线

```mermaid
xychart-beta
    title "frgfm/holocron 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 326 --> 328
    line [327, 327]
```

2026-11-26 327 → 2026-12-25 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bae1dd40db64` · [字段定义](../../DATASET.md)*
