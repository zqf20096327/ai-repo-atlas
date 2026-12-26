# amgasanoff/AM-Studio

⭐ 60 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**跨平台本地 AI 图像生成/修复/放大桌面 GUI，基于 stable-diffusion.cpp**

基于 stable-diffusion.cpp（Vulkan/Metal 后端）的原生桌面 GUI，免 Python/PyTorch/CUDA 依赖与手动 C++ 编译。提供 Create/Edit/Upscale 三模式工作区，内置模型管理器一键下载量化 GGUF 模型及配套编码器、VAE 与 ESRGAN 放大器；支持老照片修复、划痕除尘、上色、去物、外扩、LoRA 与最多 3 张参考图；高清扫描图按重叠分块全分辨率处理；支持整文件夹批量处理（含 TIFF）。安装为各平台预编译安装包/便携包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置模型管理器一键下载 GGUF 模型、VAE 与 ESRGAN 放大器
- 照片修复预设：去划痕、上色、去物、外扩、LoRA、3 参考图
- HD 分块修复与前后对比滑块/修复画笔等润饰工具
- Vulkan/Metal 运行，无 Python/PyTorch/CUDA 依赖

## 适用场景

- 在本地 GPU/iGPU 上生成 AI 图像
- 修复与上色老照片、家庭扫描件
- 对图片或整文件夹做 2x/4x 放大

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L16: - **Built-in Model Manager (1-Click Download):** Download ready-to-use quantized GGUF builds inside the app (**Fibo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3617039bb06d` · [字段定义](../../DATASET.md)*
