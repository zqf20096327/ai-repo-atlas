# amgasanoff/AM-Studio

⭐ 54 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成/修复/放大的一站式跨平台桌面 GUI**

基于 stable-diffusion.cpp 的轻量原生桌面 GUI，覆盖 Windows、Linux、macOS（Apple Silicon），提供文生图、照片编辑、老照片修复与 2x/4x 放大，运行于 Vulkan/Metal，无需 Python/PyTorch/CUDA 或手动 C++ 编译。内置模型管理器一键下载量化 GGUF 模型及配套编码器、VAE 与 ESRGAN 放大器；支持 LoRA、最多 3 张参考图、高清分块修复、批量文件夹处理、中英双语界面与生成历史。通过 Releases 页提供各平台安装包。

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

- 三模式工作区：Create/Edit/Upscale 单窗口布局
- 应用内一键下载 GGUF 模型（FLUX.2/FLUX.3 Klein、Qwen-Image Edit 等）及 VAE、ESRGAN 放大器
- 老照片修复预设：去划痕、上色、物体移除、外扩，支持 LoRA 与 3 张参考图
- 高清分块修复、批量文件夹处理（含 TIFF）、双语 UI 零重载切换

## 适用场景

- 在本地 GPU/核显上离线生成与编辑图像
- 修复上色老照片并 4x 放大输出
- 批量处理整个文件夹的图片修复或放大

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L16: - **Built-in Model Manager (1-Click Download):** Download ready-to-use quantized GGUF builds inside the app (**Fibo

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 45 --> 53
    line [46, 47, 49, 52]
```

2026-12-16 46 → 2026-12-19 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `09a92dbb838b` · [字段定义](../../DATASET.md)*
