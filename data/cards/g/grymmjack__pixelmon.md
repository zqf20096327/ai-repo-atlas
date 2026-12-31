# grymmjack/pixelmon

⭐ 71 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/grymmjack/pixelmon) · 个人维护

**本地像素画 sprite 生成 CLI：文本提示一步产出游戏可用像素图**

基于本地 ComfyUI 服务器与 SDXL + Pixel Art XL LoRA 的像素画生成工具，通过一条命令的 CLI 封装，安装脚本自动检测 GPU（NVIDIA CUDA / AMD ROCm / CPU）并配置对应 PyTorch。提供 56 种调色板、13 种抖动算法、sprite 动画序列、图层级文件输出、3D 模型生成（Hunyuan3D）、批量渲染与多 GPU render farm，另带浏览器 GUI（预设、画廊、队列）。开发者称需要专门针对像素画训练的模型，通用模型降采样效果不佳；AMD 路径在 RX 6600 上实测，RX 7000/9000 与 Windows AMD 标注未测试。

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

- 一条命令生成像素 sprite，自动检测 NVIDIA/AMD/CPU 并配置
- 56 种内置调色板与 13 种抖动算法，输出调色板锁定的真像素图
- sprite 动画循环（行走/攻击等 1/4/8 方向）与图层面板导出（DRAW/PSD/Krita/GIMP）
- 多 GPU render farm 与带预设/画廊/队列的浏览器 GUI

## 适用场景

- 为独立游戏批量生成角色 sprite 与材质贴图
- 制作老式 RPG 风格的动态头像与动画序列
- 把现有图片转换为像素画或修复放大小像素图

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Generate game-ready pixel-art sprites from a text prompt with **one command**,
> L142: A thin, friendly CLI (`pixelmon`) over a local **ComfyUI** server, plus a custom
> L144: small, palette-locked sprite. You type a prompt; you get a PNG. The visual

## 星数曲线

```mermaid
xychart-beta
    title "grymmjack/pixelmon 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 66 --> 72
    line [67, 68, 69, 70, 71, 71]
```

2026-12-02 67 → 2026-12-31 71（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d95fb2b8adf4` · [字段定义](../../DATASET.md)*
