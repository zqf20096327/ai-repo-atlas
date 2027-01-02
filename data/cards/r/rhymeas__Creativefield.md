# rhymeas/Creativefield

⭐ 101 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/rhymeas/Creativefield) · [官网](https://www.creativefield.app) · 个人维护

**本地 GPU 上的开源图像/视频/3D 生成工作室，基于 ComfyUI**

运行在自有电脑上的开源创作工具：输入文字或图片，生成图片、短视频或 3D 模型，底层通过 ComfyUI 调度本地模型。功能覆盖文生图、图生视频、单图新视角、重打光、变体、一键抠背景、剪辑截帧，另含分层照片编辑器 FotoField 与 Film Studio。要求 Windows 加 NVIDIA 显卡与较大磁盘空间；Mac 版未经测试，无 Linux 安装包；安装器未签名，网站版需自有 Comfy API key。代码为 GPL-3.0-only，模型遵循各自许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ComfyUI 的本地生成：文字/图片输入产出图片、视频、3D 模型
- 功能含图生视频、单图新视角、重打光、变体、抠背景与剪辑
- 通过 native-workflows/ 目录以 manifest 方式添加新工具，可在应用内导入 ComfyUI 工作流
- 提供 Windows/Mac 安装包，也可用 Node.js 22+ 从源码运行

## 适用场景

- 在自己的 GPU 上生成图片和短视频
- 对已有照片做换视角、重打光、抠背景等编辑
- 由单张照片生成 3D 模型

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **A free, open-source studio for pictures, film and 3D on your own computer.** You type a few words or drop a pictur
> L66: - **Windows** with an **NVIDIA graphics card**, driver 580 or newer. A stronger card is faster. It is developed on 
> L97: - **Models on your computer:** pi-H3 and HyperFlow H3 Flash for video, MiniMax H3 and MiniMax H3 Image, FLUX 3 Klei

## 星数曲线

```mermaid
xychart-beta
    title "rhymeas/Creativefield 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 73 --> 102
    line [75, 76, 77, 79, 81, 83, 84, 86, 88, 89, 91, 92, 93, 95, 99, 100, 100]
```

2026-12-03 75 → 2027-01-02 100（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d2361fd077b0` · [字段定义](../../DATASET.md)*
