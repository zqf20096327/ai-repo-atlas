# amgasanoff-bot/AM-Studio

⭐ 32 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/amgasanoff-bot/AM-Studio) · [官网](https://amgasanoff-bot.github.io/AM-Studio/) · 个人维护

**Linux 本地图像生成与照片修复的 Vulkan 桌面 GUI**

面向 Debian/Ubuntu/Kubuntu 用户的原生桌面 GUI，打包预编译的 stable-diffusion.cpp Vulkan 二进制（sd-cli），无需 PyTorch/CUDA 与手动 C++ 编译。内置模型管理器一键下载量化模型（Fibo 2.0 Edit Turbo、FLUX.1-schnell、SDXL-Turbo）及配套编码器与 VAE 文件；支持 txt2img 与基于指令参考图的 img2img 编辑，含 6 个照片修复/调色预设；组件自动匹配配置、双语界面（EN/RU）、本地输出画廊。安装为 .deb 包，需支持 Vulkan 的 GPU 与最低 16 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- .deb 包内置预编译 stable-diffusion.cpp Vulkan 二进制，支持 AMD/NVIDIA/Intel GPU
- 应用内一键下载 GGUF 量化模型及配套 CLIP/T5/VAE 组件
- 6 个内置照片编辑预设（修复上色、去噪锐化、背景虚化等）
- 切换基础模型时自动匹配 VAE/CLIP/LLM 组件

## 适用场景

- 在 Linux 上用 Vulkan GPU 本地生成图像
- 对老照片做修复、上色与去噪处理
- 通过指令参考图对照片进行编辑

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: **AM-Studio** is a lightweight native Linux desktop GUI (Debian / Ubuntu / Kubuntu) for local image generation and p
> L7: The `.deb` package bundles a pre-compiled `stable-diffusion.cpp` Vulkan binary (`sd-cli`) with full support for AMD 

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff-bot/AM-Studio 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2 --> 33
    line [4, 8, 9, 13, 23, 31, 31]
```

2026-11-30 4 → 2026-12-08 31（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b9807d353a5a` · [字段定义](../../DATASET.md)*
