# MieMieeeee/ComfyUI-Mie-Tela

⭐ 326 · Python · 推送 2026-12-30 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**ComfyUI 插件：调用 Tela 运行时生成带音频的视频并编辑/放大图像视频**

在 ComfyUI 中封装官方 Tela 运行时的自定义节点集：可生成带音频的视频（FL2VA）、从参考图/参考视频生成（Ref2VA）、替换主体、视频续接、配音替换、人脸修复（YOLO/SAM3 追踪）、ControlNet 控制（深度/姿态/边缘）以及两阶段 AV Latent 原生放大，支持加速 LoRA。插件内置运行时下载与版本管理（Check Runtime / Update Tela），推荐 Windows/Linux 使用 Tela v0.6.1（cu128 默认、cu134 可选）。无实体 32GB 内存的机器部分功能未经测试，显存与内存预算需按节点设置控制。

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

- 在 ComfyUI 节点图中调用官方 Tela 运行时生成带音频的视频
- 支持最多 16 个参考视频与 16 个独立音频片段的 Ref2VA References V2
- 两阶段 AV Latent 原生放大、续接（Extend V2）与配音替换（Dub Video）
- 内置运行时下载/更新管理，支持 GITHUB_ENDPOINT 镜像下载

## 适用场景

- 在 ComfyUI 工作流中生成带音轨的视频
- 用参考视频提取人物动作并替换背景场景
- 对已有视频续接、放大或替换配音
- 低显存环境下按 VRAM Budget 运行 H3 模型

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **Recommended runtime for Windows and Linux: Tela v0.6.1** (cu128 by default, cu134 optional). Fresh installs and *

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 65 --> 349
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245, 258, 270, 282, 296, 314, 326]
```

2026-12-10 88 → 2026-12-31 326（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5f233f78f314` · [字段定义](../../DATASET.md)*
