# amgasanoff/AM-Studio

⭐ 52 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成/修复/4x 放大的跨平台桌面 GUI**

基于 stable-diffusion.cpp 的原生桌面图形界面，覆盖 Windows、Linux、macOS Apple Silicon，提供文生图、照片编辑、老照片修复与 2x/4x 放大三类工作区，通过 Vulkan 或 Apple Metal 运行，无需安装 Python/PyTorch/CUDA 或手动编译 C++。内置模型管理器一键下载 GGUF 量化模型及配套 VAE、编码器与 ESRGAN 放大器，支持 LoRA、最多 3 张参考图、outpainting、批量文件夹处理，界面支持英俄双语实时切换，通过各平台安装包分发。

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

- 三模式工作区：Create / Edit / Upscale（2x/4x 放大）
- 内置模型管理器一键下载 GGUF 模型与 ESRGAN 放大器
- HD 分块修复与前后对比滑块、修复画笔等精修工具
- Vulkan/Metal 后端，无需 Python/PyTorch/CUDA

## 适用场景

- 在本地 GPU/集成显卡上生成与编辑图像
- 修复老照片：去划痕、上色、去污点
- 批量处理整个文件夹的图像修复或放大
- 对高分辨率扫描件做分块原生分辨率处理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5d894511c01e` · [字段定义](../../DATASET.md)*
