# amgasanoff/AM-Studio

⭐ 62 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成、照片修复与 4x 放大的跨平台桌面 GUI**

基于 stable-diffusion.cpp（Vulkan/Metal 后端）的桌面 GUI，提供文生图、照片编辑、老照片修复（上色/去划痕/去物）、外扩与 2x/4x 放大。内置模型管理器一键下载量化 GGUF 模型及配套 VAE、ESRGAN 放大器，支持 LoRA、最多 3 张参考图、高清分块修复、批量文件夹处理与双语（EN/RU）界面。通过安装包或便携包分发，无需 Python/PyTorch/CUDA 环境或手动编译。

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

- 基于 stable-diffusion.cpp 的 Vulkan/Metal 本地推理，无需 Python/PyTorch/CUDA
- 内置模型管理器一键下载 GGUF 量化模型与配套 VAE、ESRGAN 放大器
- 照片修复预设、高清分块修复、批量文件夹处理
- 英/俄双语界面零刷新切换与 3 套主题

## 适用场景

- 在无 CUDA 的普通 GPU/核显电脑上本地生成图像
- 批量修复老照片、上色、去除划痕与灰尘
- 对高分辨率扫描件做分块无损放大
- 管理并下载量化 GGUF 图像模型

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L16: - **Built-in Model Manager (1-Click Download):** Download ready-to-use quantized GGUF builds inside the app (**Fibo
> L40: * **GPU:** Any GPU / iGPU with **Vulkan** support (AMD Radeon, NVIDIA, Intel) or **Apple Metal** (M1–M5)

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 45 --> 63
    line [46, 47, 49, 52, 54, 58, 59, 60, 61, 62, 62]
```

2026-12-16 46 → 2027-01-01 62（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `832b729240d6` · [字段定义](../../DATASET.md)*
