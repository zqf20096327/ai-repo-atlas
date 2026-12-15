# amgasanoff-bot/AM-Studio

⭐ 45 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/amgasanoff-bot/AM-Studio) · [官网](https://amgasanoff-bot.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成与照片修复的跨平台桌面 GUI**

基于 stable-diffusion.cpp 的原生桌面应用（Windows/Linux/macOS），提供本地文生图、指令式照片编辑、老照片修复上色及 2x/4x ESRGAN 放大，通过 Vulkan/Apple Metal 运行，无需 Python/PyTorch/CUDA 与手动编译。内置模型管理器一键下载 GGUF 量化模型（FLUX、SD3、SDXL 等）及编码器/VAE，支持预设、批量文件夹处理、前后对比滑块与历史参数还原。UI 双语（EN/RU）。安装方式为各平台安装包或便携包。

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

- 一键下载 GGUF 量化模型与配套编码器/VAE/ESRGAN 放大器
- 文生图与指令式照片编辑/修复/上色（--ref-image）
- 批量文件夹处理（含 TIFF）与分块 ESRGAN 放大、OOM 保护
- Vulkan/Metal 后端，无需 Python/PyTorch/CUDA 或编译

## 适用场景

- 在本地电脑上生成 AI 图像而不依赖云服务
- 修复和上色老家庭照片并放大 2x/4x
- 批量处理整个文件夹的图片修复与放大

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L19:  * Download ready-to-use quantized GGUF builds right inside the app (`Fibo 2.0 Edit Turbo`, `FLUX.2 Klein 4B / 9B`,
> L21: * **Text-to-Image, Photo Restoration & Colorization:**

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff-bot/AM-Studio 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 0 --> 49
    line [4, 8, 9, 13, 23, 31, 32, 34, 40, 45, 45]
```

2026-11-30 4 → 2026-12-15 45（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b7168ab0e063` · [字段定义](../../DATASET.md)*
