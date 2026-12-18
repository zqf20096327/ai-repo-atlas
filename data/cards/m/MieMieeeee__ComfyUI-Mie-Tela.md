# MieMieeeee/ComfyUI-Mie-Tela

⭐ 176 · Python · 推送 2026-12-17 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**ComfyUI 插件：通过 Tela 运行时生成 MiniMax H3 图像与带音轨视频**

在 ComfyUI 中接入官方 Tela 运行时的自定义节点包，调用 MiniMax H3 模型生成图像与带音频的视频。功能覆盖 FL2VA 文本/首尾帧生视频、Ref2VA 多参考输入（最多九图、一参考视频、三个音频参考）、帧定位 pin、加速 LoRA 六步采样、原生与两段式 AV Latent 放大、分段长视频续写与指令式图像编辑。提供运行时版本管理与 Windows/Linux 安装恢复，性能控制含 VRAM 与系统内存预算、模型驻留与采样预览。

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

- FL2VA 文本/首帧/首尾帧生成带音频视频；Ref2VA 支持九图+参考视频+多音频参考
- 加速 LoRA 六步 Pika 采样，多适配器堆叠且各自独立强度与应用模式
- 原生与两段式 AV Latent 上采样，支持分段长视频与逐段换提示词
- Tela Check Runtime 管理运行时版本，支持 cu128/cu134 与官方包导入

## 适用场景

- 在 ComfyUI 工作流里从文本或参考素材生成带音频的视频
- 用参考图和参考视频合成指定角色或动作的视频片段
- 对已生成的视频片段做高分辨率放大与分段续写
- 用指令编辑已有图片或从文本生成图像

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: Generate MiniMax H3 images and video with audio in ComfyUI using the official Tela runtime. **New Windows and Linux
> L17: - **FL2VA** generates video with audio from text, a starting image or a pair of first and last frames.

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 80 --> 184
    line [88, 99, 108, 115, 124, 151, 158, 176]
```

2026-12-10 88 → 2026-12-18 176（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0aba4e358542` · [字段定义](../../DATASET.md)*
