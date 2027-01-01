# MieMieeeee/ComfyUI-Mie-Tela

⭐ 338 · Python · 推送 2026-12-31 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**在 ComfyUI 中调用 Tela 运行时生成 MiniMax H3 音视频**

ComfyUI 自定义节点插件，通过官方 Tela 运行时在 ComfyUI 内生成带音频的视频、编辑图像、替换片段中的主体并放大已有图像视频。功能覆盖 FL2VA、Ref2VA、加速 LoRA、两阶段 AV Latent 上采样、视频续写、RefMod 多参考视频/音频、FaceFix、配音等。插件管理 Tela 运行时的下载与更新（推荐 v0.6.1），支持 VRAM/RAM 预算、模型驻留、多 GPU 选择。面向使用 ComfyUI 的视频生成用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 ComfyUI 内调用官方 Tela 运行时生成带音频的视频
- Ref2VA References V2 支持最多 16 个参考视频与 16 条音频
- 两阶段 AV Latent 原生上采样与 VRAM/RAM 预算控制
- 多 GPU 选择与运行时诊断（Check Runtime）

## 适用场景

- 在 ComfyUI 工作流中生成带音轨的 H3 视频
- 从多个参考视频合成人物动作与场景设置
- 低显存环境下限制 VRAM 预算运行 H3 渲染
- 对已有视频续写、配音或放大分辨率

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L17: ## What this plugin implements
> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **Recommended runtime for Windows and Linux: Tela v0.6.1** (cu128 by default, cu134 optional). Fresh installs and *

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 21 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 63 --> 363
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245, 258, 270, 282, 296, 314, 326, 338]
```

2026-12-10 88 → 2027-01-01 338（+250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9b4a13b2f365` · [字段定义](../../DATASET.md)*
