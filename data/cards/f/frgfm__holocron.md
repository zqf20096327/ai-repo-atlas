# frgfm/holocron

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/frgfm/holocron) · [官网](https://frgfm.github.io/holocron) · 个人维护

**面向 CV 开发者的 PyTorch 深度学习技巧与模型实现库**

以 PyTorch 库形式实现近期计算机视觉技巧，覆盖图像分类（ResNet、ReXNet、RepVGG、Darknet 系列等）、目标检测（YOLOv1/v2/v4）、语义分割（U-Net/++/3+）的模型结构，以及损失函数、优化器（AdaBelief、AdEMAMix 等）。提供 Imagenette 为主的预训练分类检查点与延迟基准，附参考训练脚本、Gradio 演示和 FastAPI 部署模板。检测任务无预训练检查点，YOLOv3 未作为检测器实现，完整 CUDA/VOC 训练验证尚待完成。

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

- 提供分类/检测/分割等视觉任务的模型实现与部分预训练检查点
- 内置 PolyLoss、CIoU、AdaBelief、AdEMAMix 等损失与优化器实现
- 提供参考训练脚本与 CPU/GPU 延迟基准复现脚本
- 附 Core ML 导出流程，可将轻量 OCR 模型打包为 419 KB 包供 iPhone 离线使用

## 适用场景

- 在 PyTorch 项目中直接调用 ReXNet、RepVGG 等网络结构训练分类器
- 用合成数据训练轻量 OCR 识别模型并导出 Core ML 部署到 iPhone
- 通过 FastAPI 模板将训练好的分类模型部署为 REST 服务

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L35: Implementations of recent Deep Learning tricks in Computer Vision, easily paired up with your favorite framework an
> L126: ### Models for vision tasks
> L128: - Object Detection: YOLOv1, YOLOv2, YOLOv4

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2aa443f1742b` · [字段定义](../../DATASET.md)*
