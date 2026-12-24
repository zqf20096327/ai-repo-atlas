# grymmjack/pixelmon

⭐ 70 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/grymmjack/pixelmon) · 个人维护

**游戏开发者一条命令生成像素风游戏精灵图的 CLI**

本地 ComfyUI 服务器之上的 CLI 封装，用 SDXL + Pixel Art XL LoRA（可选 FLUX.2 klein 第二引擎）从文本提示生成调色板锁定的小尺寸像素精灵 PNG。install.sh 自动检测 NVIDIA/AMD/CPU 并配置对应 PyTorch 与启动参数；支持 56 种调色板、13 种抖动算法、精灵动画循环、图层数出（DRAW/PSD/Krita/GIMP）、Hunyuan3D 生成 3D 模型、多 GPU 渲染农场批处理，另附浏览器 GUI 与 208 个预设。需下载模型文件，README 基于 RX 6600 与 Titan Xp 实测给出性能数据。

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

- 一条命令生成调色板锁定的像素精灵（SDXL + Pixel Art XL LoRA）
- install.sh 自动检测 NVIDIA CUDA / AMD ROCm / CPU 并配置 PyTorch
- 精灵动画循环、图层导出与 3D 模型（Hunyuan3D 2）生成
- 多 GPU 渲染农场与浏览器 GUI（208 个预设）

## 适用场景

- 为老式 RPG 或独立游戏批量生成整套精灵图
- 按 PICO-8/EGA 等复古调色板产出带透明通道的素材
- 从现有图片生成行走/攻击等 8 方向动画帧

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Generate game-ready pixel-art sprites from a text prompt with **one command**,
> L140: A thin, friendly CLI (`pixelmon`) over a local **ComfyUI** server, plus a custom
> L150: ## GPU support (NVIDIA · AMD · CPU)

## 星数曲线

```mermaid
xychart-beta
    title "grymmjack/pixelmon 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-24"]
    y-axis "stars" 65 --> 71
    line [66, 67, 68, 69, 70, 70]
```

2026-11-25 66 → 2026-12-24 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2ff6edaf8c70` · [字段定义](../../DATASET.md)*
