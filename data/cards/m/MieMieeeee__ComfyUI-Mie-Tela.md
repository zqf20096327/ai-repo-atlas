# MieMieeeee/ComfyUI-Mie-Tela

⭐ 190 · Python · 推送 2026-12-18 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**ComfyUI 插件：调用 Tela 运行时生成带音频视频与图像编辑**

在 ComfyUI 内接入官方 Tela 运行时（默认 v0.5.24 cu128，可在线更新）的自定义节点集合。功能包括 FL2VA 文本/首尾帧生成带音频视频、Ref2VA 组合最多九张参考图与参考音频、FastH3 Omni 与 Viggle Remake 做参考视频生成与主体替换、Ideogram 4.6 图像编辑与多图合成、MiniMax H3 文生图与指令改图、Spectral 光谱追踪加速、六步 Pika 加速 LoRA、原生与两段式 AV Latent 放大、长视频分段续写。README 提供 Windows 与 Linux 安装路径，运行依赖 CUDA 与 FFmpeg/FFprobe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FL2VA/Ref2VA 生成带音频视频，支持帧钉与参考音频
- Spectral 光谱追踪在采样中途调整计算分辨率
- 六步 Pika 加速 LoRA 与多适配器堆叠
- 原生及两段式 AV Latent 放大与长视频续写

## 适用场景

- 在 ComfyUI 工作流里用文字或参考图生成带音频的视频
- 用参考图替换视频中的角色或道具
- 对已有图像和视频做放大与修复
- 用指令编辑图像或做多图合成

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L73: - **FL2VA** generates video with audio from text, a starting image or a pair of first and last frames.
> L17: **New Windows and Linux installations default to Tela v0.5.24 (cu128), with cu134 also available.** Updating the pl

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 78 --> 200
    line [88, 99, 108, 115, 124, 151, 158, 176, 190]
```

2026-12-10 88 → 2026-12-19 190（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `833e97d8401b` · [字段定义](../../DATASET.md)*
