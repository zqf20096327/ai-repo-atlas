# mflux-community/mflux

⭐ 2,761 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mflux-community/mflux) · 组织维护

**Mac 用户用 MLX 原生本地运行最新生成式图像模型**

对多个 Hugging Face Diffusers/Transformers 生成式图像模型逐行移植为 Apple MLX 实现，全部从零编写、仅复用 tokenizers，设计保持精简与显式。提供 CLI 与 Python API 两种调用方式，支持文本到图像、图像到图像、LoRA 微调、ControlNet、放大、深度估计（Depth Pro）、抠图填充、量化与本地模型加载等。首次运行自动下载模型；主要面向 Apple Silicon，另给出 DGX/NVIDIA 的安装方式。各模型能力差异需查阅各自 README。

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

- FLUX.1/FLUX.2、Z-Image、Qwen Image、SeedVR2、Depth Pro 等 17 个模型家族的 MLX 从零实现
- 支持 LoRA（多 LoRA、LyCORIS LoKr）、ControlNet、inpainting、放大与量化
- CLI 与 Python API 双入口，uv tool install 一条命令安装
- mflux.web 命名空间包允许独立分发 UI 实现，mflux.extras 支持插件扩展

## 适用场景

- 在 Mac 上本地生成图像而无需依赖云端服务
- 为 FLUX/Qwen 等模型训练和使用 LoRA 微调
- 用 SeedVR2/ControlNet 对图片做放大或深度条件控制
- 基于 mflux.web 命名空间开发自己的图像生成界面

## 场景标签

`图像生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L10: Run the latest state-of-the-art generative image models locally on your Mac in native MLX!
> L16: MFLUX is a line-by-line MLX port of several state-of-the-art generative image models from the Huggingface Diffusers
> L85: |Z-Image|Nov 2025|6B|Distilled & Base|Yes|Fast, small, very good quality and realism.|

## 星数曲线

```mermaid
xychart-beta
    title "mflux-community/mflux 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2621 --> 2773
    line [2633, 2636, 2642, 2647, 2648, 2651, 2656, 2661, 2664, 2667, 2670, 2672, 2674, 2679, 2697, 2704, 2711, 2716, 2720, 2725, 2730, 2740, 2747, 2753, 2754, 2759, 2761]
```

2026-11-24 2,633 → 2026-12-23 2,761（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3ce0e532da89` · [字段定义](../../DATASET.md)*
