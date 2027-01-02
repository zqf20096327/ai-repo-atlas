# mflux-community/mflux

⭐ 2,805 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mflux-community/mflux) · 组织维护

**在 Mac 上以原生 MLX 本地运行最新生成式图像模型**

MFLUX 是多个 Hugging Face Diffusers/Transformers 生成式图像与视频模型的逐行 MLX 移植实现，全部用 MLX 从零实现，仅使用 Transformers 的 tokenizer。通过 CLI 命令或 Python API 生成图像，首次运行自动下载模型权重。支持 Z-Image、FLUX.1/.2/.3、Qwen Image、FIBO、SeedVR2、Depth Pro 等多个模型家族，提供量化、LoRA 微调与加载、ControlNet、图像编辑、放大、深度估计等功能。面向在 Apple Silicon Mac 上本地运行这些模型的用户，另提供 DGX/NVIDIA 安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FLUX、Qwen Image、Z-Image、SeedVR2 等多个模型家族的原生 MLX 实现
- 支持 LoRA 加载/训练（含 multi-LoRA、LyCORIS LoKr）、ControlNet、inpainting、放大
- 提供量化与本地模型加载，Apple M1 系列 GPU 可用 Float16 计算
- CLI 与 Python API 两种使用方式，uv tool install 一条命令安装

## 适用场景

- 在没有云 GPU 的 Mac 上本地生成图像
- 对 FLUX/Qwen 等模型做 LoRA 微调训练
- 图像编辑、参考图生成、放大与深度图提取

## 场景标签

`图像生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L10: Run the latest state-of-the-art generative image models locally on your Mac in native MLX!
> L16: MFLUX is a line-by-line MLX port of several state-of-the-art generative image models from the Huggingface Diffusers
> L123: - Text-to-image and image-to-image generation.

## 星数曲线

```mermaid
xychart-beta
    title "mflux-community/mflux 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2654 --> 2812
    line [2667, 2670, 2672, 2674, 2679, 2697, 2704, 2711, 2716, 2720, 2725, 2730, 2740, 2747, 2753, 2754, 2759, 2761, 2766, 2770, 2774, 2778, 2782, 2790, 2796, 2799, 2799]
```

2026-12-04 2,667 → 2027-01-02 2,799（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `515bfdba3937` · [字段定义](../../DATASET.md)*
