# mflux-community/mflux

⭐ 2,774 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mflux-community/mflux) · 组织维护

**在 Mac 上本地运行最新生成式图像/视频模型的原生 MLX 实现**

MFLUX 将 Huggingface Diffusers/Transformers 中的多个生成式图像模型逐行移植为 MLX 实现，全部从头用 MLX 编写，仅复用 Transformers 的 tokenizer。提供 CLI 与 Python API 两种使用方式，支持量化、本地模型加载、LoRA 微调与多 LoRA、ControlNet、放大、图像编辑等功能，并支持 schedulers、元数据导出与 mflux.web 命名空间下的第三方 UI 包及 mflux.extras 插件机制。面向在 Apple Silicon（及 NVIDIA 环境）上本地生成图像的用户。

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

- 多个生成式图像模型家族的 MLX 从零实现（Z-Image、FLUX.1/2/3、Qwen Image、SeedVR2、Depth Pro 等）
- LoRA 微调与多 LoRA 加载，含 LyCORIS LoKr 支持
- ControlNet、深度条件、inpainting、放大与多图编辑
- CLI 与 Python API，量化与本地模型加载

## 适用场景

- 在我的 Mac 上不依赖云端服务本地生成图像
- 用 LoRA 微调定制图像生成风格
- 对图片做编辑、inpainting 或放大处理
- 做 Depth Pro 深度估计

## 场景标签

`图像生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L16: MFLUX is a line-by-line MLX port of several state-of-the-art generative image models from the Huggingface Diffusers
> L10: Run the latest state-of-the-art generative image models locally on your Mac in native MLX!
> L123: - Text-to-image and image-to-image generation.

## 星数曲线

```mermaid
xychart-beta
    title "mflux-community/mflux 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2635 --> 2786
    line [2647, 2648, 2651, 2656, 2661, 2664, 2667, 2670, 2672, 2674, 2679, 2697, 2704, 2711, 2716, 2720, 2725, 2730, 2740, 2747, 2753, 2754, 2759, 2761, 2766, 2770, 2774]
```

2026-11-27 2,647 → 2026-12-26 2,774（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4ab99f729031` · [字段定义](../../DATASET.md)*
