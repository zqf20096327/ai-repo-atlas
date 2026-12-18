# mflux-community/mflux

⭐ 2,740 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mflux-community/mflux) · 组织维护

**Mac 本地运行的 MLX 生成图像/视频模型集合**

将 Huggingface Diffusers/Transformers 中的多个生成图像模型从零移植为 Apple MLX 原生实现，以 CLI 与 Python API 提供文本生成图像、图像编辑、LoRA 微调、ControlNet、放大与深度估计等功能，支持量化、本地模型加载与多 LoRA。面向在 Mac 上本地运行这些模型的用户；通过 uv 安装，也提供 DGX/NVIDIA 的安装路径，模型权重首次运行时自动下载。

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

- 多模型家族的 MLX 从零实现（Z-Image、FLUX.2、Qwen Image 等）
- 支持 LoRA/LyCORIS、ControlNet、inpainting、放大与深度图提取
- 提供 CLI 与 Python API，支持量化与本地模型加载
- mflux.web 命名空间与 mflux.extras 插件扩展机制

## 适用场景

- 在 Mac 上本地生成图像而不依赖云端服务
- 对扩散模型做 LoRA 微调训练
- 做图像编辑、inpainting 与放大处理
- 基于 mflux.web 或插件构建自己的 UI/API

## 场景标签

`图像生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L10: Run the latest state-of-the-art generative image models locally on your Mac in native MLX!
> L16: MFLUX is a line-by-line MLX port of several state-of-the-art generative image models from the Huggingface Diffusers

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e08a2113bc7c` · [字段定义](../../DATASET.md)*
