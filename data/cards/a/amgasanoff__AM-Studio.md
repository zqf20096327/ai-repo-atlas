# amgasanoff/AM-Studio

⭐ 58 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成/修复/超分的跨平台桌面 GUI**

基于 stable-diffusion.cpp（Vulkan/Metal 后端）的轻量原生桌面应用，提供文生图、照片编辑、老照片修复与 2x/4x 超分三类工作区。内置模型管理器一键下载 GGUF 量化模型及配套编码器、VAE、ESRGAN 超分模型；支持 LoRA、最多 3 张参考图、HD 分块处理、批量文件夹处理、双语（EN/RU）界面。通过 Releases 页面分发安装包，无需 Python/PyTorch 或手动编译 C++。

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

- 三模式工作区：Create/Edit/Upscale
- 内置模型管理器一键下载 GGUF 模型与 ESRGAN 超分文件
- HD 分块恢复与修复笔刷等精修工具
- 批量文件夹处理（含 TIFF）与自动宽高比检测

## 适用场景

- 在无 CUDA 的普通 GPU/iGPU 上本地生成图像
- 修复与上色老家庭照片并 4x 放大
- 批量处理整文件夹的扫描件或图片

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L39: * **OS:** Windows 10/11 (x64), Ubuntu 22.04–26.04 / Debian 12+ / Fedora / ALT Linux, macOS 13+ (Apple Silicon)
> L41: * **RAM / VRAM:** 8–16 GB minimum (16–32 GB recommended for `9B` and `Q8_0` models)

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 45 --> 59
    line [46, 47, 49, 52, 54, 58]
```

2026-12-16 46 → 2026-12-22 58（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6c111483b728` · [字段定义](../../DATASET.md)*
