# YanNyeinHtet/EggLab

⭐ 85 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/YanNyeinHtet/EggLab) · [官网](https://github.com/YanNyeinHtet/EggLab/releases/latest) · 个人维护

**Windows 本地 AI 图像生成与编辑，驱动 PhotoCraft 的设计代理**

面向 Windows 的本地图像生成与编辑桌面应用（Electron），以浮动面板形式为 PhotoCraft 画布提供设计代理：按文档分组的对话、文生图（40 步质量或 8 步 turbo LoRA，最高 2048 px）、参考图编辑与图层放置/导出。推理引擎为 stable-diffusion.cpp 加载 Qwen-Image-2.1 模型，模型与渲染留在本地磁盘。安装包自动按 GPU（CUDA/Vulkan/CPU 回退）下载引擎，需单独安装 PhotoCraft，代理运行时为 OpenCode，聊天模型可在 OpenCode providers 中配置。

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

- Qwen-Image-2.1 + stable-diffusion.cpp 本地推理，无云渲染
- 设计代理可操作 PhotoCraft 的图层、蒙版、文本与导出
- 安装器按 GPU 自动选择 CUDA/Vulkan/CPU 引擎并 SHA-256 校验
- 生成结果作为图层放置到画布或导出分层文件

## 适用场景

- 在无网络依赖的本地环境生成和编辑图像
- 让代理按对话把生成图直接放进 PhotoCraft 画布图层
- 8 GB 显卡上通过量化模型与降级重试完成渲染

## 场景标签

`图像生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Local AI image generation and editing for Windows.** A floating egg opens a design agent
> L6: Everything runs on your own GPU: Qwen-Image-2.1 on
> L15: - **Generate images** (quality 40-step or turbo 8-step LoRA) at up to 2048 px.

## 星数曲线

```mermaid
xychart-beta
    title "YanNyeinHtet/EggLab 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07"]
    y-axis "stars" 49 --> 88
    line [52, 68, 72, 79, 83, 84, 85, 85]
```

2026-11-20 52 → 2026-12-07 85（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f44fb18e26e0` · [字段定义](../../DATASET.md)*
