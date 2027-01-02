# MieMieeeee/ComfyUI-Mie-Tela

⭐ 343 · Python · 推送 2027-01-01 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**在 ComfyUI 中调用 Tela 运行时生成带音频的 MiniMax H3 视频**

ComfyUI 自定义节点插件，通过官方 Tela 运行时在 ComfyUI 工作流中生成带音频的视频、编辑图像、替换片段中的主体、放大已有图像与视频。支持 FL2VA、Ref2VA、加速 LoRA、两段式 AV Latent 上采样、视频续写与配音、多参考视频与多音色输入。插件管理运行时的安装与更新（推荐 Tela v0.6.1，可选导入 v0.6.3），提供 VRAM 预算、GPU 选择、模型驻留等内存控制选项。面向使用 ComfyUI 的生成工作流用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 ComfyUI 中生成带音频的 MiniMax H3 视频与图像编辑
- 支持 FL2VA、Ref2VA、加速 LoRA 与两段式 AV Latent 上采样
- 内置 Tela 运行时的安装、更新与多版本管理（v0.5.26–v0.6.3）
- GPU 设备选择、VRAM 预算、One Shot 与模型驻留等内存控制

## 适用场景

- 在 ComfyUI 工作流中生成带音轨的视频
- 受限显存环境下通过 VRAM 预算运行 H3 模型
- 多参考视频与多角色配音的视频合成
- 对已有图像和视频做原生上采样与续写

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI-Mie-Tela
> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **Recommended runtime for Windows and Linux: Tela v0.6.1** (cu128 by default, cu134 optional). Fresh installs and *

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 63 --> 363
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245, 258, 270, 282, 296, 314, 326, 338, 338]
```

2026-12-10 88 → 2027-01-02 338（+250）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2d1abcad544c` · [字段定义](../../DATASET.md)*
