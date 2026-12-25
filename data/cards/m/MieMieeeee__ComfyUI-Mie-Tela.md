# MieMieeeee/ComfyUI-Mie-Tela

⭐ 258 · Python · 推送 2026-12-24 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**在 ComfyUI 中调用 Tela 运行时生成 MiniMax H3 带音频视频**

ComfyUI 自定义节点插件，在 ComfyUI 内接入官方 Tela 运行时，用于生成带音频的视频、编辑图像、替换片段中的主体、以及对既有图像与视频做升采样。支持 FL2VA、Ref2VA、加速 LoRA、两阶段 AV Latent 升采样、RefMod 引用文件、Model Residency 常驻模型与 VRAM Budget 控制。插件版本 0.25.1，默认搭配 Tela v0.5.25（cu128，可选 cu134），Windows/Linux 提供安装与更新路径，并附带视频教程、示例工作流与 FAQ。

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

- 通过官方 Tela 运行时在 ComfyUI 生成带音频视频与图像编辑
- 支持 FL2VA、Ref2VA、加速 LoRA 与两阶段 AV Latent 升采样
- RefMod 可复用引用文件与 Model Residency 常驻 H3 worker
- 支持 Tela v0.5.25/v0.5.26 运行时切换与导入归档更新

## 适用场景

- 在 ComfyUI 工作流中生成带音频的 MiniMax H3 视频
- 对已有图像和视频做升采样与主体替换
- 在受限显存环境下按 VRAM 预算运行生成任务
- 保存 latent 后重启 ComfyUI 继续分段生成

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L17: ## What this plugin implements
> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **New installs and regular updates on Windows and Linux still use Tela v0.5.25** (cu128 by default, cu134 available

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 71 --> 275
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245, 258]
```

2026-12-10 88 → 2026-12-25 258（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c159f54a2815` · [字段定义](../../DATASET.md)*
