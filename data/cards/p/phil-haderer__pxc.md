# phil-haderer/pxc

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 用户带来本地 AI 生图/修图的 ComfyUI 伴生应用**

PxC 是 PhotoCraft 图像编辑器的伴生应用，通过本机运行的 ComfyUI 调用本地模型，在编辑器文档中以新图层返回结果。提供八种生成模式：文生图、版式生图、扩图、选区填充、选区移除、五种图像编辑、精修与放大，另含 BiRefNet/RMBG/SAM 3 抠图、内置 LLM 提示词增强、三变体挑选、队列批处理与模型文件一键下载。仅支持本地模型（GPU 推理），需 PhotoCraft 0.23.1+、8 GB VRAM 及约 12-20 GB 磁盘空间；为非官方社区项目。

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

- 八种生成模式：文生图/扩图/填充/移除/编辑/精修/放大等，结果以新图层返回
- 支持 Ideogram 4.6、Qwen Image 2.1、Flux 3 Klein 等本地模型及自定义 checkpoint
- 内置 LLM 提示词增强，草图/涂鸦模式下可读图自动生成提示词
- SAM 3/BiRefNet/RMBG 抠图与 ComfyUI 跨机网络运行

## 适用场景

- 在 PhotoCraft 中用提示词生成或局部编辑图像
- 选区级填充、移除与换装等修图操作
- 本地批量处理文件夹中的图片生成任务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L10: Pick a function, type a prompt, press Generate: the result arrives as a new layer in your document.
> L90: - **Supported models:** local only, they run in ComfyUI on your GPU.

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 356
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303, 312, 316, 317, 319, 323, 327, 327]
```

2026-11-26 29 → 2026-12-25 327（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `32d2ec23fd95` · [字段定义](../../DATASET.md)*
