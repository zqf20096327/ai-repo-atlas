# phil-haderer/pxc

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**本地生成式 AI 伴生应用：在 PhotoCraft 中完成文生图与图像编辑**

PhotoCraft 图像编辑器的伴生应用，通过本地运行的 ComfyUI 调用图像模型，提供文生图、布局生图、扩图、选区填充、选区移除、图像编辑、细化与放大八种生成模式，结果以新图层形式返回文档。支持 Ideogram、Qwen Image、Flux 等本地模型与自定义模型文件，内置 LLM 提示词增强与草图读图功能，提供 BiRefNet/RMBG/SAM 3 抠图。要求 8 GB VRAM 以上的 GPU、PhotoCraft 0.23.1+ 与常驻运行的 ComfyUI。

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

- 八种生成模式（文生图/布局/扩图/填充/移除/编辑/细化/放大），结果作为新图层进入文档
- 仅支持本地模型，运行于用户自己的 GPU 上的 ComfyUI
- 内置 LLM 提示词增强，草图与涂鸦模式可读图自动生成提示词
- 提供"下载缺失文件"按模型打包下载到对应 ComfyUI 目录

## 适用场景

- 在设计文档中直接生成图像并作为图层继续编辑
- 对选区做填充、移除或按参考图替换局部内容
- 放大或细化小尺寸、模糊、压缩过的图片

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L90: - **Supported models:** local only, they run in ComfyUI on your GPU.
> L105: - **Eight generation modes** (what each does, with tips: Functions at a glance):

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 0 --> 356
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303, 312, 316, 317, 319, 323, 327]
```

2026-11-26 29 → 2026-12-24 327（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2ebbcc2247e5` · [字段定义](../../DATASET.md)*
