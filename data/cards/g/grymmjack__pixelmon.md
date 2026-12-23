# grymmjack/pixelmon

⭐ 70 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/grymmjack/pixelmon) · 个人维护

**给游戏开发者的文本生成像素风 sprite 的 CLI 工具**

基于本地 ComfyUI 服务器的命令行工具，通过 SDXL + Pixel Art XL LoRA（或 FLUX.2 klein 引擎）从文本提示生成像素画 sprite，并做真降采样、调色板锁定与清理。install.sh 自动检测 GPU（NVIDIA CUDA / AMD ROCm / CPU）并配置对应 PyTorch。功能涵盖 56 个调色板、38 种风格预设、sprite 动画循环、分层导出、3D 网格生成、批量渲染与多 GPU 渲染农场，另附浏览器 GUI。开发者机器为 AMD RX 6600（Debian 13, ROCm）。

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

- 一条命令生成 sprite：SDXL + Pixel Art XL LoRA + 真降采样与调色板锁定
- 自动检测 GPU 厂商（NVIDIA CUDA / AMD ROCm / CPU）并应用对应启动配置
- 支持 sprite 动画循环、深度/法线贴图生成与 Hunyuan3D 2 的 3D 模型输出
- 56 个内置调色板、38 种风格预设、65+ GUI 预设与多 GPU 渲染农场

## 适用场景

- 为独立游戏批量生成整套 sprite 资产（--batch 列表驱动）
- 按 PICO-8/EGA 等经典调色板生成复古风格素材
- 为旧游戏重制与原尺寸完全一致的 sprite（--fit-to）
- 从一张图生成 3D 道具模型并附贴图与 UV

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Generate game-ready pixel-art sprites from a text prompt with **one command**,
> L138: A thin, friendly CLI (`pixelmon`) over a local **ComfyUI** server, plus a custom
> L150: `install.sh` and `launch-comfyui.sh` **auto-detect the GPU vendor** and configure

## 星数曲线

```mermaid
xychart-beta
    title "grymmjack/pixelmon 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-23"]
    y-axis "stars" 65 --> 71
    line [66, 67, 68, 69, 70, 70]
```

2026-11-24 66 → 2026-12-23 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d8201f61095b` · [字段定义](../../DATASET.md)*
