# amgasanoff/AM-Studio

⭐ 59 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**跨平台本地 AI 图像生成与照片修复桌面 GUI**

基于 stable-diffusion.cpp 的原生桌面 GUI，覆盖 Windows、Linux、macOS Apple Silicon，提供图像生成、照片编辑、老照片修复与 2x/4x 放大。三模式工作区（Create/Edit/Upscale），内置模型管理器一键下载量化 GGUF 模型及配套编码器、VAE 与 ESRGAN 放大器。使用 Vulkan / Apple Metal 后端，无需 Python/PyTorch/CUDA 或手动 C++ 编译。支持 LoRA、最多 3 张参考图、HD 分块处理、批量文件夹处理与双语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三模式工作区：文生图、照片编辑、独立 2x/4x 放大
- 内置模型管理器一键下载 GGUF 模型及 VAE/ESRGAN 组件
- Vulkan/Metal 后端，无需 Python/PyTorch/CUDA
- HD 分块处理、批量文件夹处理、EN↔RU 双语界面

## 适用场景

- 在本地无 CUDA 环境下用 Vulkan/Metal 生成图像
- 修复与上色老照片、去除划痕灰尘
- 对整文件夹图像批量放大或预设修复

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L16: - **Built-in Model Manager (1-Click Download):** Download ready-to-use quantized GGUF builds inside the app (**Fibo
> L40: * **GPU:** Any GPU / iGPU with **Vulkan** support (AMD Radeon, NVIDIA, Intel) or **Apple Metal** (M1–M5)

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 45 --> 60
    line [46, 47, 49, 52, 54, 58, 59, 59]
```

2026-12-16 46 → 2026-12-26 59（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `27941ed5a5a3` · [字段定义](../../DATASET.md)*
