# MieMieeeee/ComfyUI-Mie-Tela

⭐ 282 · Python · 推送 2026-12-26 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**ComfyUI 节点：调用 Tela 运行时生成带音频的 MiniMax H3 图像与视频**

ComfyUI 自定义节点，在 ComfyUI 内使用官方 Tela 运行时生成带音频的视频、编辑图像、替换片段中的主体，以及对已有图像视频做放大。功能覆盖 FL2VA/Ref2VA、加速 LoRA、两段式 AV Latent 放大、ControlNet 深度/姿势/边缘控制、视频续写、多参考视频与多音色、FaceFix 面部修复。插件通过 Check Runtime 菜单管理 Tela 运行时版本（当前推荐 v0.6.1，可手动选 v0.5.26），支持 Windows 与 Linux，部分旧版本运行时在 32GB 内存系统存在采样后宿主内存检查问题。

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

- 在 ComfyUI 中接入官方 Tela 运行时生成带音频的 H3 视频与图像
- 支持最多 16 个参考视频与 16 个独立音频片段的多参考输入（Ref2VA V2）
- ControlNet V2 支持 depth/pose/edges，作用于 FL2VA 与 Ref2VA 首阶段
- 内置运行时管理：Check Runtime 查看/更新版本，支持导入官方压缩包

## 适用场景

- 在 ComfyUI 工作流里生成带音频的 MiniMax H3 视频
- 对已有图像和视频做原生放大或 RefVSR 精修
- 用多参考视频组合不同人物、动作与场景
- 对视频中人脸做检测定位与修复

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **Recommended runtime for Windows and Linux: Tela v0.6.1** (cu128 by default, cu134 optional). Fresh installs and *

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 69 --> 301
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245, 258, 270, 282]
```

2026-12-10 88 → 2026-12-27 282（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a199a0f8d824` · [字段定义](../../DATASET.md)*
