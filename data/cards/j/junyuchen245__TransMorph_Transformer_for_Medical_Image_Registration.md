# junyuchen245/TransMorph_Transformer_for_Medical_Image_Registration

⭐ 640 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/junyuchen245/TransMorph_Transformer_for_Medical_Image_Registration) · 个人维护

**基于 Transformer 的医学图像无配准模型实现（PyTorch）**

作者论文的 PyTorch 官方实现，发表于 Medical Image Analysis 2022。提供四个变体（TransMorph、TransMorph-diff、TransMorph-bspl、TransMorph-Bayes）及仿射模型，覆盖单模态与多模态配准，内置 6 种图像相似度损失与 4 种形变正则器。附 8 个基线配准方法与 4 个 Transformer 基线的训练/推理脚本、预处理 IXI 与 OASIS 数据集、预训练模型，另有脑 MRI 配准 Docker 镜像与轻量部署包。主要面向医学图像分析研究者。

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

- 四种 TransMorph 变体，含微分同胚与贝叶斯不确定性估计版本
- 6 种相似度损失（MSE/NCC/SSIM/MI/LMI/MIND-SSC）与 4 种形变正则器
- 提供 IXI/OASIS 预处理数据集、预训练模型与可复现训练/推理脚本
- 提供脑 MRI 配准 Docker 镜像与轻量配准部署包

## 适用场景

- 脑部 MRI 或 CT 影像的患者间非刚性配准
- 复现论文中 Learn2Reg 挑战任务的配准结果
- 医学影像研究中对比不同配准基线方法
- 需要配准不确定性估计的下游分析

## 场景标签

 · 领域:医学影像/计算机视觉

## 证据(README 行号)

> L6: This is a **PyTorch** implementation of my paper:
> L23: 1. ***TransMorph:*** A hybrid Transformer-ConvNet network for image registration.
> L36: TransMorph supports both **mono-** and **multi-modal** registration. We provided the following loss functions for *

## 星数曲线

```mermaid
xychart-beta
    title "junyuchen245/TransMorph_Transformer_for_Medical_Image_Registration 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 639 --> 641
    line [640, 640]
```

2026-12-28 640 → 2026-12-31 640（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `72c01936f0d8` · [字段定义](../../DATASET.md)*
