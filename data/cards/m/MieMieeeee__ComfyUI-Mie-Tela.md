# MieMieeeee/ComfyUI-Mie-Tela

⭐ 282 · Python · 推送 2026-12-26 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**ComfyUI 插件：调用 Tela 运行时生成带音频的 MiniMax H3 图像与视频**

ComfyUI 自定义节点插件，通过官方 Tela 运行时生成带音频的视频、编辑图像、替换片段主体、放大图像与视频。支持 FL2VA、Ref2VA、加速 LoRA、两段式 AV Latent 上采样，以及 ControlNet 面部修复、视频续写、多参考视频/语音、模型驻留等节点。提供 Windows/Linux 安装说明、FFmpeg 下载、52 个示例工作流与视频教程；推荐 Tela v0.5.25 运行时（cu128 默认）。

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

- FL2VA / Ref2VA 生成带音频视频，支持加速 LoRA 与两段式 AV Latent 上采样
- ControlNet V2（深度/姿态/边缘）、FaceFix 面部检测修复（YOLO/SAM 3）
- 多参考视频（最多 16 段）与多角色语音，模型驻留减少重复加载
- 内置 Update Tela 运行时下载/导入与诊断节点

## 适用场景

- 在 ComfyUI 中生成带音轨的 H3 视频
- 用参考视频和语音驱动人物与场景的合成剪辑
- 对现有图像和视频做原生放大与 RefVSR 精修
- 为角色换装/换脸类片段做主体替换与面部修复

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L17: ## What this plugin implements
> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **Recommended runtime for Windows and Linux: Tela v0.5.25** (cu128 by default, cu134 optional). Fresh installs and 

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 70 --> 288
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245, 258, 270]
```

2026-12-10 88 → 2026-12-26 270（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ea49c7847c21` · [字段定义](../../DATASET.md)*
