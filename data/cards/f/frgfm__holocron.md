# frgfm/holocron

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/frgfm/holocron) · [官网](https://frgfm.github.io/holocron) · 个人维护

**PyTorch 计算机视觉组件库：提供模型/损失/优化器实现**

以 PyTorch 扩展库形式实现近年计算机视觉论文中的模型与训练技巧：分类（ReXNet、RepVGG、Darknet 系列、MobileOne 等）、目标检测（YOLOv1/v2/v4）、语义分割（U-Net/UNet++/UNet3+）、损失函数、卷积层与优化器（AdaBelief、AdEMAMix 等）。面向在 PyTorch 上训练视觉模型的开发者，提供预训练权重、训练参考脚本、Gradio 演示、FastAPI 部署模板与 Core ML 导出。部分 YOLO 训练实现尚在修复验证中，无预训练检测权重发布。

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

- 覆盖分类、检测、分割三大视觉任务的模型实现与预训练权重
- 提供损失函数、卷积层、注意力与优化器等组件层
- FastAPI + Docker 的模型 REST API 部署模板
- Core ML 导出与 iOS 端 OCR 示例（合成数据训练）

## 适用场景

- 在 PyTorch 中快速调用近期论文的视觉模型结构
- 训练并部署图像分类/OCR 模型为 REST API
- 为移动端训练轻量文字识别模型并导出 Core ML

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L35: Implementations of recent Deep Learning tricks in Computer Vision, easily paired up with your favorite framework an
> L130: - Image Classification: Res2Net (based on the great implementation from Ross Wightman), Darknet-24, Darknet-19, Da

## 星数曲线

```mermaid
xychart-beta
    title "frgfm/holocron 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 326 --> 328
    line [327, 327]
```

2026-11-25 327 → 2026-12-24 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c83ca6e17ff9` · [字段定义](../../DATASET.md)*
