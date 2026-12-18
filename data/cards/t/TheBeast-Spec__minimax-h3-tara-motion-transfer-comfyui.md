# TheBeast-Spec/minimax-h3-tara-motion-transfer-comfyui

⭐ 3 · 推送 2026-11-18 · [GitHub](https://github.com/TheBeast-Spec/minimax-h3-tara-motion-transfer-comfyui) · 个人维护

**用一张图+一段视频做角色动作迁移的 ComfyUI 工作流**

源自 Noncoder 教程的 ComfyUI workflow：输入一张角色图与一段短视频，用 MiniMax H3 Reference-to-Video 模型加 TARA LoRA（Temporally Aligned Reference Attention）逐帧对齐生成新视频，保留原片段音频可选。含 8 步 Turbo 采样、1.5× 重绘提升手部细节、自动尺寸与帧数计算、motion_transfer 提示词模板。要求更新版 ComfyUI、NVIDIA GPU（RTX 50 系文本编码器，30/40 系提供备选编码器）、约 43 GB 模型磁盘空间与支持 CUDA 13 的驱动。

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

- 一张图 + 一段短视频生成角色动作迁移视频，可保留原片段音频
- TARA LoRA 逐帧对齐动作时机；8 步 Turbo LoRA 采样
- 可选 1.5× latent 上采样重绘（更清晰的手部/面部）
- 自动尺寸与帧数计算，帧数限定 17n+5

## 适用场景

- 让画册/游戏角色按真人视频的动作动起来
- 生成保留原视频节奏的角色动画短片
- 参考教程学习 ComfyUI 中的动作迁移工作流搭建

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A ComfyUI workflow from Noncoder's tutorial on motion transfer with MiniMax H3 and the TARA LoRA.
> L5: Give it one picture of a character and one short video of someone moving. The character from the picture performs th
> L24: - **An NVIDIA graphics card.** Tested on an RTX 5070 Ti (16 GB VRAM) with 32 GB of RAM.

## 星数曲线

```mermaid
xychart-beta
    title "TheBeast-Spec/minimax-h3-tara-motion-transfer-comfyui 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `da6c6865d642` · [字段定义](../../DATASET.md)*
