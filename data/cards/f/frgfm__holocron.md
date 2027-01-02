# frgfm/holocron

⭐ 327 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/frgfm/holocron) · [官网](https://frgfm.github.io/holocron) · 个人维护

**给 CV 开发者提供 PyTorch 实现的视觉组件与紧凑模型库**

Holocron 是一个 PyTorch 库，提供来自近期论文的计算机视觉层、损失函数、优化器与紧凑模型（ResNet/ReXNet/RepVGG/Darknet 系列、YOLOv1-v4、U-Net 系列），可用于自建训练循环、微调小型分类器或训练可在 iPhone 上离线运行的 OCR 文本读取模型。提供分类预训练权重（多针对 Imagenette 10 类）、训练参考脚本、Gradio 演示应用、FastAPI REST 部署模板与延迟基准。定位与 timm/torchvision 并存使用，权重不互换；目标检测为实验性，无预训练检测权重发布。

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

- 提供层、损失、优化器与分类/检测/分割模型的 PyTorch 实现
- Core ML 导出支持 8 位压缩权重用于 iPhone 离线 OCR
- 支持 Muon/MuSGD/Schedule-free AdamW/Lion 等优化器选项
- 提供 Gradio 演示、Hugging Face Spaces 在线演示与 FastAPI 部署模板

## 适用场景

- 在我的训练循环中加入 Focal Loss、CIoU 等论文组件
- 训练可在 iPhone 离线运行的紧凑 OCR 文本读取模型
- 用参考脚本在公开数据集上训练分类、检测或分割模型
- 通过 FastAPI 模板将图像分类模型部署为 REST API

## 场景标签

`目标检测` `OCR` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L39: Holocron is a PyTorch library of computer vision layers, losses, optimizers and compact models from recent papers.
> L40: Use it to add one of these components to your own training loop, fine-tune a small classifier,

## 星数曲线

```mermaid
xychart-beta
    title "frgfm/holocron 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 326 --> 328
    line [327, 327]
```

2026-12-03 327 → 2027-01-02 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `580f6c0e9c40` · [字段定义](../../DATASET.md)*
