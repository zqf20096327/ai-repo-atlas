# amgasanoff/AM-Studio

⭐ 58 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/amgasanoff/AM-Studio) · [官网](https://amgasanoff.github.io/AM-Studio/) · 个人维护

**本地 AI 图像生成/修复/放大的跨平台桌面 GUI**

基于 stable-diffusion.cpp（Vulkan / Apple Metal）的桌面图形界面，覆盖 Windows、Linux、macOS (Apple Silicon)，提供图像生成、照片编辑、老照片修复与 2x/4x 放大三类工作区。内置模型管理器可一键下载量化 GGUF 模型及配套编码器、VAE 与 ESRGAN 放大器；支持 LoRA、最多 3 张参考图、高清分块修复、批量文件夹处理与 EN/RU 双语界面。宣称无需 Python/PyTorch/CUDA 或手动 C++ 编译。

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

- Create / Edit / Upscale 三模式单窗口工作区
- 内置模型管理器一键下载 GGUF 模型、VAE 与 ESRGAN 放大器
- 高清分块修复（重叠分块 + 四边融合）与批量文件夹处理
- 通过 Vulkan / Apple Metal 运行，无需 CUDA 或 PyTorch

## 适用场景

- 在本地电脑生成 AI 图像，无需云服务
- 修复上色老照片并去除划痕灰尘
- 批量对整文件夹图片做 2x/4x 放大

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: **AM-Studio** is a lightweight native cross-platform desktop GUI (**Windows 10–11, Linux, macOS Apple Silicon**) fo
> L15: - **3-Mode Workspace (`Create` · `Edit` · `Upscale`):** Clean single-window layout that automatically hides irrelev

## 星数曲线

```mermaid
xychart-beta
    title "amgasanoff/AM-Studio 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 45 --> 59
    line [46, 47, 49, 52, 54, 58, 58]
```

2026-12-16 46 → 2026-12-23 58（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ba7586cf5eb8` · [字段定义](../../DATASET.md)*
