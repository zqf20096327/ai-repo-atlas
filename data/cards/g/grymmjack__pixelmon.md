# grymmjack/pixelmon

⭐ 70 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/grymmjack/pixelmon) · 个人维护

**给游戏开发者的文本生成像素风 sprite 的一键 CLI**

通过一条命令把文本提示词转为游戏可用的像素 sprite：底层驱动本地 ComfyUI 服务器，使用 SDXL + Pixel Art XL LoRA，并经自定义节点做真降采样与调色板锁定。安装脚本自动检测 GPU（NVIDIA CUDA / AMD ROCm / CPU）并配置对应 PyTorch。支持 56 种调色板、13 种抖动、38 种风格预设、sprite 动画循环、批量渲染、多 GPU 渲染农场，另有浏览器 GUI（预设、画廊、队列、导出到游戏目录）。开发验证平台为 AMD RX 6600（Debian 13, ROCm）。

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

- 一键 CLI：prompt 直接输出 palette-locked 的 PNG sprite
- 自动检测 GPU 厂商并配置 CUDA / ROCm / CPU PyTorch 环境
- 56 种调色板、13 种抖动算法、38 种已测试风格
- 多 GPU 渲染农场与批量 sprite 清单渲染

## 适用场景

- 为复古风格游戏批量生成 sprite 和肖像
- 生成可平铺的 3D 模型纹理与贴图
- 把现有图片转成像素画并做 inpaint 编辑
- 在 AMD 显卡上本地运行图像生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Generate game-ready pixel-art sprites from a text prompt with **one command**,
> L136: A thin, friendly CLI (`pixelmon`) over a local **ComfyUI** server, plus a custom
> L148: `install.sh` and `launch-comfyui.sh` **auto-detect the GPU vendor** and configure

## 星数曲线

```mermaid
xychart-beta
    title "grymmjack/pixelmon 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-21"]
    y-axis "stars" 64 --> 71
    line [65, 66, 67, 68, 69, 70, 70]
```

2026-11-22 65 → 2026-12-21 70（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `183e3019faec` · [字段定义](../../DATASET.md)*
