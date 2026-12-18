# mflux-community/mflux

⭐ 2,747 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mflux-community/mflux) · 组织维护

**Mac 本地原生 MLX 运行多种开源图像生成模型**

将多个 Hugging Face Diffusers/Transformers 生态的生成图像模型逐行移植为 Apple MLX 原生实现，全部从零编写、仅复用 Transformers 的 tokenizer。提供 CLI（uv tool 安装）与 Python API，支持文生图、图生图、LoRA 微调与多 LoRA、ControlNet、图像编辑、放大、深度估计等功能，并支持量化与本地模型加载。另设 mflux.web 命名空间包机制供第三方构建 UI，mflux.extras 提供可选插件扩展。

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

- 支持 20+ 模型家族（FLUX.1/.2、Z-Image、Qwen Image、SeedVR2、Depth Pro 等）的 MLX 原生实现
- LoRA 多加载、LyCORIS LoKr、LoRA 微调训练支持
- ControlNet、深度条件、inpainting、放大与多图编辑
- 量化、本地模型加载与 Apple M1 系列 GPU Float16 计算

## 适用场景

- 在 Mac 上无需 GPU 服务器本地生成图像
- 为图像生成模型做 LoRA 微调训练
- 对图像做深度估计或放大处理
- 基于 mflux.web 命名空间构建自己的图像生成 UI

## 场景标签

`图像生成` `微调` `模型量化` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: Run the latest state-of-the-art generative image models locally on your Mac in native MLX!
> L16: MFLUX is a line-by-line MLX port of several state-of-the-art generative image models from the Huggingface Diffusers
> L85: |Z-Image|Nov 2025|6B|Distilled & Base|Yes|Fast, small, very good quality and realism.|

## 星数曲线

```mermaid
xychart-beta
    title "mflux-community/mflux 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2615 --> 2751
    line [2626, 2628, 2629, 2630, 2633, 2636, 2642, 2647, 2648, 2651, 2656, 2661, 2664, 2667, 2670, 2672, 2674, 2679, 2697, 2704, 2711, 2716, 2720, 2725, 2730, 2740]
```

2026-11-19 2,626 → 2026-12-18 2,740（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a11f40aaedea` · [字段定义](../../DATASET.md)*
