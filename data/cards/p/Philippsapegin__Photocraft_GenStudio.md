# Philippsapegin/Photocraft_GenStudio

⭐ 22 · Python · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/Philippsapegin/Photocraft_GenStudio) · 个人维护

**为 PhotoCraft 图像编辑器添加 AI 填充/选择/消除与生图功能**

面向 PhotoCraft 图像编辑器的 AI 功能套件，提供选区内生成填充（Ai Fill）、物体移除画笔、主体/天空/背景 AI 选择，以及文生图面板 GenGate。采用三引擎架构：Direct 内置运行时、经本机 ComfyUI Python 运行的预设、连接自定义工作流的 ComfyUI Gate。安装方式为 Windows x64 附加包 ZIP + Setup.cmd，对官方 PhotoCraft 各版本做版本化补丁适配，内置 CUDA 运行时（数 GB），模型文件夹可复用 ComfyUI/models。标注为 Work in progress。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三个引擎可选：Direct 内置运行时 / ComfyUI 预设 / ComfyUI Gate 自定义工作流
- Ai Fill、AI Remove Brush、AI 选择（YOLO-World v2 + SAM3 分割）等原生编辑工具
- 预设自动匹配模型组件，支持 Qwen Image 2.1 / FLUX 3 / FIBO 2.0 Edit Turbo
- Constant LoRA 与 LoRA Explorer：浏览、设置强度/触发词并拖拽进提示词

## 适用场景

- 在 PhotoCraft 选区内做生成式填充与物体移除
- 以参考图和提示词批量生成新图层
- 复用已有 ComfyUI 模型目录与自定义工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L6: A work-in-progress suite for PhotoCraft, adding AI fill, selection and object removal, alongside a straightforward i
> L12: - **Three engines:** Direct uses the built-in runtime; ComfyUI runs GenGate presets through your installed ComfyUI 
> L46: **Windows x64 · NVIDIA CUDA GPU for local AI processing.**

## 星数曲线

```mermaid
xychart-beta
    title "Philippsapegin/Photocraft_GenStudio 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-28", "2026-12-29"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-30 20 → 2026-12-29 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4320656a6bb0` · [字段定义](../../DATASET.md)*
