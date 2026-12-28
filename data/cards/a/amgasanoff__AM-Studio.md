# amgasanoff/AM-Studio

⭐ 61 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成/修复/放大的跨平台桌面 GUI**

基于 stable-diffusion.cpp 的桌面图形界面（Windows/Linux/macOS），提供三种工作区：文生图、照片编辑、2x/4x 放大。内置模型管理器一键下载量化 GGUF 模型及配套编码器、VAE 与 ESRGAN 放大器。功能涵盖老照片修复（去划痕/上色）、对象移除、外扩、LoRA 支持、最多 3 张参考图、高清分块处理、批量文件夹处理与双语界面。通过 Vulkan 或 Apple Metal 运行，无需 Python/PyTorch/CUDA 或手动 C++ 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置模型管理器一键下载 GGUF 模型与配套 VAE/ESRGAN 文件
- 照片修复预设：黑白修复、去划痕、上色、对象移除、外扩、LoRA
- HD 分块处理高分辨率扫描件并带前后对比/修复画笔工具
- 批量文件夹处理（含 TIFF）与 2x/4x 放大

## 适用场景

- 在本地 GPU 上生成图像而无需安装 Python/PyTorch 环境
- 修复和放大老家庭照片
- 批量处理整个文件夹的图像修复或放大

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L40: * **GPU:** Any GPU / iGPU with **Vulkan** support (AMD Radeon, NVIDIA, Intel) or **Apple Metal** (M1–M5)

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 45 --> 62
    line [46, 47, 49, 52, 54, 58, 59, 60, 61]
```

2026-12-16 46 → 2026-12-28 61（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3039e76e9b5c` · [字段定义](../../DATASET.md)*
