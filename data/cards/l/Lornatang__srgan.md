# Lornatang/srgan

⭐ 484 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Lornatang/srgan) · [官网](https://arxiv.org/abs/1609.04802) · 个人维护

**PyTorch 实现的 SRGAN/SRResNet 图像超分辨率训练与推理工具**

以 Python 包形式提供 SRGAN 与 SRResNet 的实现，支持 2×、4×、8× RGB 图像超分辨率。提供 CLI（srgan 命令）与 Python API：下载预训练权重、批量推理（CUDA/CPU、半精度）、在 Set5/Set14 等基准上计算 PSNR/SSIM、以及从 ImageNet 子集训练与对抗微调，支持断点续训与 TensorBoard。仅支持 Python 3.12/3.13，权重通过 Release 分发并带 SHA-256 校验。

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

- 9 个预训练权重（SRGAN/SRResNet/判别器 × 2×/4×/8×），带 SHA-256 校验下载
- srgan CLI 与 Python API 双入口，支持目录批量推理与 --half 半精度
- Set5/Set14 评估报告 PSNR/SSIM，训练支持 --resume 断点续训
- 先训练 SRResNet 再对抗微调 SRGAN 的流程配置

## 适用场景

- 将漫画、照片等 RGB 图像放大 2×/4×/8×
- 在自己的数据集上复现或训练超分辨率模型
- 在 Set5/Set14/Urban100 基准上评估超分模型指标

## 场景标签

`图像视频处理` `模型训练` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: Train SRResNet, fine-tune SRGAN and upscale RGB images at 2×, 4× or 8× in PyTorch.
> L18: srgan download srgan-x4
> L26: Prediction selects CUDA when available. Use `--device cpu` for the CPU or `--device cuda:1` to select a GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Lornatang/srgan 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 482 --> 485
    line [483, 484, 484]
```

2026-12-27 483 → 2027-01-01 484（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e306d4a3ba83` · [字段定义](../../DATASET.md)*
