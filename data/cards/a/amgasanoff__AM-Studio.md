# amgasanoff/AM-Studio

⭐ 62 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**跨平台桌面 GUI：本地 AI 图像生成、修复与 4x 放大**

基于 stable-diffusion.cpp（Vulkan / Metal 后端）的原生桌面应用，覆盖 Windows、Linux、macOS Apple Silicon，无需 Python/PyTorch/CUDA 或手动编译。提供 Create/Edit/Upscale 三模式工作区、应用内一键下载量化 GGUF 模型与配套编码器/VAE/ESRGAN 放大器，支持照片修复、上色、去划痕、外绘、LoRA、最多 3 张参考图、高清分块处理与批量文件夹处理。安装包覆盖 exe/zip、deb/rpm 与 macOS arm64。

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

- stable-diffusion.cpp 后端，Vulkan / Metal 运行，无需 CUDA 或编译
- 应用内一键下载 GGUF 模型及配套 encoders、VAE、ESRGAN 放大器
- 照片修复预设（黑白上色、划痕/灰尘去除）与 HD 分块拼接处理
- 批量文件夹处理（含 TIFF）与 EN↔RU 双语即时切换 UI

## 适用场景

- 在无 CUDA 的家用 GPU/iGPU 上本地生成图像
- 修复和上色老照片并 2x/4x 放大
- 批量处理整文件夹高分辨率扫描件

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L16: - **Built-in Model Manager (1-Click Download):** Download ready-to-use quantized GGUF builds inside the app (**Fibo

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 45 --> 63
    line [46, 47, 49, 52, 54, 58, 59, 60, 61, 62, 62]
```

2026-12-16 46 → 2027-01-02 62（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c4e84314d85c` · [字段定义](../../DATASET.md)*
