# phil-haderer/pxc

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**PhotoCraft 的本地生成式 AI 配套应用：文生图与局部编辑**

为 PhotoCraft 图像编辑器提供配套窗口的桌面应用，通过本地运行的 ComfyUI 调用 GPU 上的模型完成生成，结果作为新图层返回文档。支持文生图、布局生图、扩图、选区填充、选区移除、编辑、精修、放大八种模式，附 BiRefNet/RMBG/SAM 3 抠图与 LLM 提示词改写。要求 PhotoCraft 0.23.1+、ComfyUI、8 GB VRAM GPU 与约 12-20 GB 磁盘空间；Windows/Linux 提供 setup 与便携 ZIP，macOS 为 beta。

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

- 八种生成模式：文生图、布局生图、扩图、选区填充/移除、编辑、精修、放大
- 本地模型经 ComfyUI 运行，结果作为新图层进入 PhotoCraft 文档
- 抠图模型 BiRefNet/RMBG-2.0/RMBG-3.0/SAM 3 与参考图 @引用机制
- Fill 与 Remove 每次生成三个变体供挑选

## 适用场景

- 在 PhotoCraft 中对选区做生成式填充或移除对象
- 用本地模型扩图、放大与风格化编辑照片
- 通过绘制布局框控制画面元素位置

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L86: - **Supported models:** local only, they run in ComfyUI on your GPU.
> L126: - **ComfyUI**: runs the AI models; leave it running while you work. Flux 2, Ideogram 4 and 4.6, Layout to Image, U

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `28eef12bf70b` · [字段定义](../../DATASET.md)*
