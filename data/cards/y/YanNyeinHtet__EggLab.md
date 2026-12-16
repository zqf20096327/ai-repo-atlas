# YanNyeinHtet/EggLab

⭐ 84 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/YanNyeinHtet/EggLab) · [官网](https://github.com/YanNyeinHtet/EggLab/releases/latest) · 个人维护

**Windows 本地 AI 图像生成编辑器：为 PhotoCraft 驱动设计代理**

一个 Electron 面板应用，为 PhotoCraft 画布应用提供设计代理：通过对话生成图像（最高 2048 px、40 步质量或 8 步 turbo LoRA）、多参考编辑、生成透明抠图，并把结果作为图层放置到 PhotoCraft 画布或导出。推理由 stable-diffusion.cpp 引擎在本地 GPU 上运行 Qwen-Image-2.1，无需 ComfyUI/Python/云渲染。安装向导自动下载 PhotoCraft、OpenCode 代理运行时、引擎与模型；聊天按文档分组隔离。安装包未签名会触发 SmartScreen 提示。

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

- 本地生成与编辑：Qwen-Image-2.1 跑在 stable-diffusion.cpp，模型与渲染留在本地磁盘
- 对话式设计代理了解 PhotoCraft 的图层、蒙版、文本与导出，结果可直接落为画布图层
- 每个 PhotoCraft 文档保留独立会话，代理生成的图片归入单独分组
- 设置向导自动检测/下载 PhotoCraft、OpenCode、引擎与模型，支持复用已有安装

## 适用场景

- 在 Windows 本地 GPU 上离线生成和编辑图像
- 通过聊天让代理把生成结果直接放入 PhotoCraft 画布做图层设计
- 多参考照片合成与透明抠图制作
- 8 GB 显卡场景下按性能数据切换 Q4_K_M/FP8 模型变体

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Local AI image generation and editing for Windows.** A floating egg opens a design agent
> L6: Everything runs on your own GPU: Qwen-Image-2.1 on
> L15: - **Generate images** (quality 40-step or turbo 8-step LoRA) at up to 2048 px.

## 星数曲线

```mermaid
xychart-beta
    title "YanNyeinHtet/EggLab 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16"]
    y-axis "stars" 49 --> 88
    line [52, 68, 72, 79, 83, 84, 85, 84, 85, 84, 84]
```

2026-11-20 52 → 2026-12-16 84（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7bb1fb4c1bab` · [字段定义](../../DATASET.md)*
