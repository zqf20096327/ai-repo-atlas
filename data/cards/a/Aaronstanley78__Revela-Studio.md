# Aaronstanley78/Revela-Studio

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Aaronstanley78/Revela-Studio) · [官网](https://github.com/Aaronstanley78/Revela-Studio/releases/latest) · 个人维护

**基于 SeedVR2 的便携式 AI 图像修复与超分桌面应用**

以 ByteDance Seed 的 SeedVR2 为核心引擎的便携 Windows 应用，无需安装器与管理员权限，所有文件留在单一文件夹内。图像侧提供扩散一步放大（×1 至 ×8 或目标分辨率）、批处理、前后对比视图与内置模型库（1.4B/3B/7B，FP16/FP8/GGUF，从 Hugging Face 下载，SHA-256 校验与断点续传），并按显卡自动配置显存优化（Offloading、BlockSwap、tiled VAE）。0.11 版新增 Video Studio：面向 VHS/Hi8 等模拟录像与电视录制，提供场景检测、自动广告段识别、交互时间线剪辑、去隔行/降噪/消嗡等修复滤镜及可选 AI 上采样。AI 上采样需 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置模型库：SeedVR2 全系模型（FP16/FP8/GGUF）应用内下载，支持断点续传与完整性校验
- 自动 GPU 显存管理：Offloading、BlockSwap、tiled VAE 按显卡自动配置
- Video Studio：场景/黑帧/静音检测，自动标记广告段，交互时间线剪辑与修复滤镜
- 便携式单文件夹运行，删除文件夹即卸载

## 适用场景

- 批量修复和放大照片，获得更高分辨率输出
- 数字化保存 VHS/LaserDisc 等模拟录像并去除广告段
- 在中等显存显卡上通过 GGUF 量化模型运行大参数修复模型

## 场景标签

`图像视频处理` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L6: AI image & video restoration powered by ByteDance Seed's **SeedVR2**. It also includes a **Video Studio** for analog
> L67: - **One-step diffusion upscaling** with SeedVR2: ×1 (restore only), ×1.5, ×2, ×3, ×4, ×6, ×8, or a target short sid
> L126: - **NVIDIA GPU for AI upscaling** (RTX 20-series or newer recommended, 6 GB VRAM minimum) with an up-to-date drive

## 星数曲线

```mermaid
xychart-beta
    title "Aaronstanley78/Revela-Studio 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 7 --> 31
    line [9, 16, 23, 25, 28, 29]
```

2026-11-30 9 → 2026-12-06 29（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8a3ddc3f28dc` · [字段定义](../../DATASET.md)*
