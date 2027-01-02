# MieMieeeee/ComfyUI-Mie-Tela

⭐ 338 · Python · 推送 2026-12-31 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**ComfyUI 插件：调用 Tela 运行时生成带音频的 MiniMax H3 视频**

在 ComfyUI 内接入官方 Tela 运行时的自定义节点包，支持文生/图生视频并带音频轨道、图像编辑、主体替换、已有图像与视频的放大，提供 FL2VA、Ref2VA（最多 16 个参考视频与 16 条音频）、加速 LoRA、两段式 AV Latent 放大、视频续写与配音（Tela Dub Video）等节点。内置运行时管理：Tela Check Runtime 检查、Update Tela 下载/导入归档、GPU 选择与多卡诊断、VRAM/RAM 预算与模型驻留控制；需要 FFmpeg，支持 GitHub 镜像下载。维护者建议 Windows/Linux 使用 Tela v0.6.1（cu128 默认，cu134 可选）。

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

- 生成带音频的视频、编辑图像、替换片段主体、放大已有图像与视频
- 运行时管理：检查/更新/导入归档，支持多 GPU 选择与 CUDA 内核诊断
- Ref2VA References V2 支持最多 16 个参考视频与 16 条独立音频
- VRAM/RAM 预算、One Shot 模型释放与自动驻留等显存控制选项

## 适用场景

- 在 ComfyUI 工作流里生成带音效的短视频
- 用多个参考视频组合人物动作与场景并分配多个角色配音
- 对已有视频做续写、配音或原生放大
- 低显存环境下按 VRAM 预算运行 H3 模型

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `02fd1cdb056f` · [字段定义](../../DATASET.md)*
