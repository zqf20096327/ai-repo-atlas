# amgasanoff/AM-Studio

⭐ 49 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff-bot.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成/修复/超分的跨平台桌面 GUI**

基于 stable-diffusion.cpp 的原生跨平台桌面 GUI，支持 Windows/Linux/macOS（Apple Silicon），通过 Vulkan/Metal 后端在本地运行 AI 图像生成、照片编辑、老照片修复与 2x/4x 放大，无需 Python/PyTorch/CUDA 或手动 C++ 编译。内置模型管理器一键下载量化 GGUF 模型及配套编码器、VAE 与 ESRGAN 放大器，提供三模式工作区、LoRA、参考图、批量处理与双语界面。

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

- 一键下载量化 GGUF 模型（含编码器、VAE、ESRGAN）
- Vulkan/Metal 后端，无需 Python/PyTorch/CUDA 或手动编译
- 老照片修复、去划痕、上色、Outpainting 与最多 3 张参考图
- HD 分块处理高分辨率扫描件，支持批量文件夹处理

## 适用场景

- 本地生成和编辑 AI 图像而不用部署 Python 环境
- 修复和放大老照片/家庭照片
- 批量处理整个文件夹的图像放大与修复

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L16: - **Built-in Model Manager (1-Click Download):** Download ready-to-use quantized GGUF builds inside the app (**Fibo

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 45 --> 50
    line [46, 47, 49]
```

2026-12-16 46 → 2026-12-18 49（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `70086291e274` · [字段定义](../../DATASET.md)*
