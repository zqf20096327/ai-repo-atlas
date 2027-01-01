# phil-haderer/pxc

⭐ 375 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 加本地生成式 AI 图像编辑的伴侣应用**

PxC 是 PhotoCraft 的伴侣应用，通过本地 ComfyUI 运行模型，向 Photoshop 风格工作流提供文生图、扩图、填充、移除、背景替换、编辑与放大等生成功能，结果以新图层形式返回文档。支持 Ideogram、Qwen Image、Flux、MiniMax、MOSS 等多个本地模型与十种生成模式，内置 LLM 提示词增强、SAM 3/BiRefNet 抠图、队列批量与自定义 LoRA 管理。仅支持本地 GPU 推理，部分模型许可限制非商用。作者来自平面设计背景，已在实际专业工作中使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十种生成模式：文生图、扩图、选区填充、移除、背景替换、放大等
- 结果以新图层形式送入 PhotoCraft 文档
- 内置 LLM 提示词增强，素描/涂鸦模式可读取画面自动写提示词
- SAM 3、BiRefNet、RMBG 系列抠图，RMBG-3.0 支持软遮罩

## 适用场景

- 在 PhotoCraft 里用本地模型给照片做填充、移除和背景替换
- 把排版布局草图直接生成完整图像
- 本地放大和修复小尺寸、模糊或压缩过的照片

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L114: - **Supported models:** local only, they run in ComfyUI on your GPU.
> L131: - **Ten generation modes** (what each does, with tips: Functions at a glance):

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 216 --> 389
    line [230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303, 312, 316, 317, 319, 323, 327, 330, 332, 339, 366, 375]
```

2026-12-03 230 → 2027-01-01 375（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d6b56411a9e7` · [字段定义](../../DATASET.md)*
