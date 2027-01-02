# Lornatang/srgan

⭐ 484 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Lornatang/srgan) · [官网](https://arxiv.org/abs/1609.04802) · 个人维护

**PyTorch 的 2×/4×/8× 单图超分辨率模型库**

以 PyTorch 实现 SRResNet 与 SRGAN，对 RGB 图像做 2×、4×、8× 单图超分辨率。提供 v1.0.0 发布的九个预训练权重（生成器/判别器，含 SHA-256 校验下载）、CLI 命令（download/predict/evaluate/train）、Python API 与大图分块推理（--tile-size）。支持两阶段训练（SRResNet→SRGAN 微调）、分布式多 GPU 与断点续训，并在 Set5/Set14/BSD100 上给出 PSNR/SSIM 基准结果。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SRResNet/SRGAN 的 2×、4×、8× 预训练权重，下载时做 SHA-256 校验
- CLI 与 Python API：predict 支持 FP16(CUDA)/FP32(CPU)、--tile-size 分块推理、批量处理
- 两阶段训练配方、torchrun 分布式训练与 --resume 断点续训
- 在 Set5/Set14/BSD100 上给出实测 PSNR/SSIM 基准表

## 适用场景

- 将低分辨率图片放大 2×/4×/8×
- 在自己的数据集上训练或微调超分模型
- 在标准基准上评估超分模型的 PSNR/SSIM/LPIPS

## 场景标签

`图像视频处理` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L3: Upscale RGB images by 2×, 4× or 8× with SRResNet and SRGAN in PyTorch.
> L12: Use Python 3.13.x and PyTorch 2.16.0 or later.

## 星数曲线

```mermaid
xychart-beta
    title "Lornatang/srgan 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 482 --> 485
    line [483, 484, 484]
```

2026-12-27 483 → 2027-01-02 484（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1b77f5aede4c` · [字段定义](../../DATASET.md)*
