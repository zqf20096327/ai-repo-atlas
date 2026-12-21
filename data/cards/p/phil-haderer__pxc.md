# phil-haderer/pxc

⭐ 319 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**为 PhotoCraft 提供本地 ComfyUI 生成式 AI 图像功能的伴侣应用**

伴侣应用，为 PhotoCraft 图像编辑器接入本地生成式 AI：通过本机运行的 ComfyUI 调用图像模型，提供文生图、布局生图、扩图、选区填充/移除、编辑、精修、放大共 8 种模式，结果以新图层形式回到文档。支持多款图像模型与自定义 checkpoint，内置 LLM 提示词增强，含 BiRefNet/RMBG/SAM 抠图模型。仅支持本地模型运行，需 GPU 至少 8 GB VRAM、PhotoCraft 0.23.1+ 与 ComfyUI，支持 Windows/Linux/macOS(beta)。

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

- 8 种生成模式：文生图、布局生图、扩图、填充、移除、编辑、精修、放大
- 仅本地模型，经 ComfyUI 在本机 GPU 上运行
- LLM 提示词增强：草稿/涂鸦模式下可读取绘图自动生成提示词
- "Download missing files" 按模型一键下载文件到对应 ComfyUI 目录

## 适用场景

- 在 PhotoCraft 中用本地模型做生成式填充和扩图
- 对照片做选区移除、风格编辑与参考图替换
- 离线环境下放大和精修图片

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L10: Pick a function, type a prompt, press Generate: the result arrives as a new layer in your document.
> L80: - **Supported models:** local only, they run in ComfyUI on your GPU.
> L95: - **Eight generation modes** (what each does, with tips: Functions at a glance):

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 348
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303, 312, 316, 317, 319]
```

2026-11-26 29 → 2026-12-21 319（+290）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `071431522fee` · [字段定义](../../DATASET.md)*
