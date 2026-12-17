# rhymeas/Creativefield

⭐ 91 · TypeScript · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/rhymeas/Creativefield) · [官网](https://www.creativefield.app) · 个人维护

**面向创作者的本地生成工作室：文字生成视频、图片与 3D**

基于 ComfyUI 的开源创意工作室，通过图形化菜单把生成工作流组织为视频、图片、3D 三类工具，本地运行依赖 Windows 与 NVIDIA GPU，也可通过 Comfy API key 在 Comfy Router 云端以自有额度渲染。内置 FotoField 照片编辑器（SAM 3 快速选择、分层、蒙版编辑）。每个功能指定单一默认模型（如本地视频用 HyperFlow H3 Flash，图像用 FLUX 3 Klein/Qwen Image 2.1），并支持把 ComfyUI 工作流模板转成应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文生视频、图生视频、关键帧时间线与效果片段等视频工具集
- FotoField 照片编辑器：SAM 3 快速选择、图层、蒙版编辑、局部重绘
- 每个功能绑定单一默认模型，本地/云端（Comfy Router）双路径
- 可浏览官方 Comfy 模板并把工作流转换成应用菜单项

## 适用场景

- 在自己的 GPU 上用文字提示生成视频和图片
- 用 FotoField 做选区、换物、重绘、放大等图片编辑
- 把 ComfyUI 工作流封装成菜单里的应用给他人使用

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L6:  Runs on ComfyUI
> L17:  **A free, open-source creative studio on ComfyUI: video, pictures and 3D from a few words, plus FotoField, an AI p
> L87: **On an RTX 4090, locally.** CreativeField has been developed and tested on a Windows computer with an RTX 4090 and

## 星数曲线

```mermaid
xychart-beta
    title "rhymeas/Creativefield 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 42 --> 93
    line [46, 49, 50, 51, 52, 57, 60, 62, 71, 73, 75, 76, 77, 79, 81, 83, 84, 86, 88, 89]
```

2026-11-18 46 → 2026-12-17 89（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `aa9832c22a38` · [字段定义](../../DATASET.md)*
