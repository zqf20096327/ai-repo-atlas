# grymmjack/pixelmon

⭐ 68 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/grymmjack/pixelmon) · 个人维护

**游戏开发者一条命令生成像素画 sprite 的 CLI**

基于本地 ComfyUI 服务器的命令行像素画 sprite 生成工具：输入文本提示词，输出真降采样、调色板锁定的 PNG sprite。内部组合 SDXL 与 Pixel Art XL LoRA，内置 56 个调色板、38 种风格引导、13 种抖动算法，支持透明 sprite、无缝贴图、sprite 动画循环、3D 网格生成与 JPEG 修复放大。安装脚本自动检测 GPU 厂商（NVIDIA/AMD/CPU）并配置对应 PyTorch；另提供浏览器 GUI、批量清单与多 GPU 渲染农场。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令从文本提示生成调色板锁定的像素 sprite
- GPU 厂商自动检测：NVIDIA CUDA / AMD ROCm / CPU
- 56 个调色板、38 种风格、13 种抖动与 sprite 动画循环
- 批量清单与多 GPU 渲染农场，另带浏览器 GUI

## 适用场景

- 为独立游戏批量生成角色 sprite 与动画循环
- 生成可平铺的 3D 模型材质贴图
- 把旧游戏 sprite 按原尺寸重制
- 将普通图片或 JPEG 修复为干净的像素画

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Generate game-ready pixel-art sprites from a text prompt with **one command**,
> L128: A thin, friendly CLI (`pixelmon`) over a local **ComfyUI** server, plus a custom

## 星数曲线

```mermaid
xychart-beta
    title "grymmjack/pixelmon 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5 --> 73
    line [10, 11, 10, 45, 47, 56, 60, 61, 64, 65, 66, 67, 68, 68]
```

2026-10-30 10 → 2026-12-04 68（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `aa8940ec0c0f` · [字段定义](../../DATASET.md)*
