# frgfm/holocron

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/frgfm/holocron) · [官网](https://frgfm.github.io/holocron) · 个人维护

**研究者的计算机视觉组件 PyTorch 库：层/损失/优化器/紧凑模型**

Holocron 以 PyTorch 库形式提供来自近期论文的计算机视觉层、损失函数、优化器与紧凑模型，覆盖图像分类、目标检测、语义分割与文本识别任务，并提供参考训练脚本、预训练 checkpoint 与延迟基准。与 timm/torchvision 配合使用但权重不互通；分类已有公开 checkpoint，检测为实验性且无预训练检测权重，分割未做基准。支持 pip 安装、Docker 部署与 Gradio 在线演示。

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

- 论文组件的 PyTorch 实现：ReXNet、RepVGG、PolyLoss、AdaBelief、AdEMAMix、Muon 等优化器
- 提供参考训练脚本，支持分类/检测/分割/文本识别四类任务
- Core ML 导出支持在 iPhone 离线运行 OCR 模型（需 Rust 构建依赖）
- Gradio 演示部署在 Hugging Face Spaces，含 FastAPI REST 部署模板

## 适用场景

- 在自己的训练循环中加入论文里的损失函数或优化器
- 微调紧凑分类模型并导出 Core ML 在移动端离线运行
- 用参考脚本训练 YOLOv4 或 U-Net 系列模型
- 通过 FastAPI 模板将分类模型部署为 REST 服务

## 场景标签

`目标检测` `OCR` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L39: Holocron is a PyTorch library of computer vision layers, losses, optimizers and compact models from recent papers.
> L43: - **Status:** image classification has published checkpoints and metrics. Semantic segmentation is not benchmarked.
> L147: - Image Classification: Res2Net (based on the great implementation from Ross Wightman), Darknet-24, Darknet-19, Da

## 星数曲线

```mermaid
xychart-beta
    title "frgfm/holocron 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 326 --> 328
    line [327, 327]
```

2026-11-28 327 → 2026-12-27 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `93cd3bb86111` · [字段定义](../../DATASET.md)*
