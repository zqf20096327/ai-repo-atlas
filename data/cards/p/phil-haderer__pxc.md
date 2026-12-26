# phil-haderer/pxc

⭐ 330 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**为 PhotoCraft 提供本地 ComfyUI 生成式 AI 图像功能的伴随应用**

PxC 是 PhotoCraft 图像编辑器的伴随应用，通过本地运行的 ComfyUI 调用 GPU 上的模型，提供文生图、布局生图、扩图、选区填充、选区移除、编辑、精修、放大八种生成模式，结果以新图层形式回到文档。支持十余个本地图像模型及自定义模型文件，内置 LLM 提示词增强与看图写提示，含抠图模型、批量队列与模型文件下载。需 PhotoCraft 0.23.1+、ComfyUI、约 8 GB 显存 GPU 与 12–20 GB 磁盘；仅测试过 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 八种生成模式（文生图/布局/扩图/填充/移除/编辑/精修/放大），结果以新图层交付
- 支持十余个本地模型及 SD 1.5、SDXL、Flux 1 等自定义模型文件（实验性）
- 内置 LLM 提示词增强，素描/涂鸦模式可读取绘图自动写提示
- BiRefNet、RMBG、SAM 3 四个抠图模型与批量队列、共享 ComfyUI

## 适用场景

- 在 PhotoCraft 中做局部填充、去物、扩图等 Photoshop 式生成操作
- 设计工作中用本地模型生成与编辑图像，不上传到云端
- 批量对一个文件夹的图片跑生成任务
- 用草图或涂鸦直接驱动图像生成与编辑

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L10: Pick a function, type a prompt, press Generate: the result arrives as a new layer in your document.
> L106: - **Eight generation modes** (what each does, with tips: Functions at a glance):

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 47 --> 352
    line [72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303, 312, 316, 317, 319, 323, 327, 327]
```

2026-11-27 72 → 2026-12-26 327（+255）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3c1e28cd0721` · [字段定义](../../DATASET.md)*
