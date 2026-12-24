# MieMieeeee/ComfyUI-Mie-Tela

⭐ 245 · Python · 推送 2026-12-23 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**在 ComfyUI 中调用 Tela 运行时生成带音频的 MiniMax H3 视频/图像**

一个 ComfyUI 自定义节点插件，通过官方 Tela 运行时生成带音频的视频、编辑图像、替换片段中的主体、放大现有图像与视频。提供 FL2VA、Ref2VA、RefMod 参考管理、加速 LoRA、两阶段 AV Latent 放大等节点与示例工作流，内置 Tela Check Runtime 节点负责运行时的下载、更新、导入与回滚。支持 Windows 与 Linux（x86_64 自动安装，ARM64 需自建运行时），依赖 FFmpeg/FFprobe 与 CUDA 构建（cu128/cu134）。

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

- 在 ComfyUI 内通过官方 Tela 运行时生成带音频视频与图像编辑
- Tela Check Runtime 节点管理运行时下载、更新、归档导入与回滚
- RefMod 可复用参考文件与两阶段 AV Latent 放大
- 提供 10+ 示例工作流与多组模型配置

## 适用场景

- 在 ComfyUI 工作流中生成带音轨的视频
- 替换视频片段中的主体或做参考引导的图像编辑
- 放大已有的图像与视频
- 用 RefMod 保存角色与语音引用并跨段续写视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L17: ## What this plugin implements
> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **New Windows and Linux installations default to Tela v0.5.25 (cu128), with cu134 also available.** Updating the pl

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 73 --> 260
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245]
```

2026-12-10 88 → 2026-12-24 245（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `9f40b4ff0f89` · [字段定义](../../DATASET.md)*
