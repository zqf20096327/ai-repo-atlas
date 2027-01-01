# amgasanoff/AM-Studio

⭐ 62 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成/修复/超分的跨平台桌面 GUI**

基于 stable-diffusion.cpp 的原生桌面图形界面，支持 Windows、Linux 与 macOS Apple Silicon，提供文生图、照片编辑、老照片修复与 2x/4x 放大三类工作区。内置模型管理器可在应用内一键下载量化 GGUF 模型及配套编码器、VAE 与 ESRGAN 放大器；依托 Vulkan 与 Apple Metal 运行，声明无需 Python/PyTorch/CUDA 或手动 C++ 编译。另支持 LoRA、最多 3 张参考图、批量文件夹处理与中英双语界面。安装通过 Releases 页的各平台安装包进行。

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

- 三模式工作区：Create · Edit · Upscale
- 应用内一键下载 GGUF 模型与配套编码器/VAE/ESRGAN
- Vulkan/Apple Metal 后端，无需 CUDA 或手动编译
- 批量文件夹处理（含 TIFF）与 HD 分块修复

## 适用场景

- 本地生成 AI 图像而不依赖云端服务
- 批量修复老照片、去划痕、黑白上色
- 对整批图片做 2x/4x 放大

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L15: - **3-Mode Workspace (`Create` · `Edit` · `Upscale`):** Clean single-window layout that automatically hides irrelev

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ae931506b5e6` · [字段定义](../../DATASET.md)*
