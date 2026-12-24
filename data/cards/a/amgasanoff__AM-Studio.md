# amgasanoff/AM-Studio

⭐ 58 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成/修复/4x 放大的跨平台桌面 GUI**

基于 stable-diffusion.cpp（Vulkan/Metal 后端）的轻量原生桌面应用，提供文生图、照片编辑、老照片修复与 2x/4x 放大三种工作区。内置模型管理器可一键下载量化 GGUF 模型及配套编码器、VAE 与 ESRGAN 放大器；支持 LoRA、最多 3 张参考图、HD 分块修复、批量文件夹处理与中英双语界面。安装方式为各平台预编译安装包/便携包，无 Python/PyTorch/CUDA 依赖，也无需手动编译 C++。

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

- 内置模型管理器一键下载 GGUF 模型与配套编码器/VAE/ESRGAN 放大器
- 三模式工作区：生成 · 编辑 · 放大
- HD 分块修复支持全原生分辨率扫描与四侧无缝拼接
- 批量文件夹处理（含 TIFF）与双语即时切换界面

## 适用场景

- 在本地无 CUDA 环境下用 Vulkan/Metal GPU 生成图像
- 修复、上色、去除划痕或扩展（Uncrop）老照片
- 批量对整个文件夹图片做修复或 2x/4x 放大

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L16: - **Built-in Model Manager (1-Click Download):** Download ready-to-use quantized GGUF builds inside the app (**Fibo

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 45 --> 59
    line [46, 47, 49, 52, 54, 58, 58]
```

2026-12-16 46 → 2026-12-24 58（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8a1fca4d3496` · [字段定义](../../DATASET.md)*
