# phil-haderer/pxc

⭐ 303 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 用户的本地生成式图像编辑伴侣应用**

以伴侣应用形式为 PhotoCraft 图像编辑器接入本地 ComfyUI 推理：选功能、输提示词、生成后结果作为新图层返回文档。提供八种生成模式（文生图、布局到图、扩图、选区填充、选区移除、五种编辑模式、细化、放大），支持十余个本地模型、参考图 @ 引用、批量队列、自定义提示词与 LoRA，内置 LLM 提示词增强与草图读图写提示。要求 8 GB VRAM GPU 与 PhotoCraft 0.23.1+。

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

- 八种生成模式，结果以新图层回到 PhotoCraft 文档
- 仅本地模型，运行于用户 GPU 上的 ComfyUI
- 选区填充/移除生成三个变体供点选应用
- 内置 LLM 提示词增强与草图/Scribble 读图写提示

## 适用场景

- 在 PhotoCraft 里对选区做生成式填充与物体替换
- 离线本地环境做扩图、放大与图像细化
- 用布局框先摆构图再生成整幅画面

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L8: Pick a function, type a prompt, press Generate: the result arrives as a new layer in your document.
> L59: - **Supported models:** local only, they run in ComfyUI on your GPU.

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 330
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303]
```

2026-11-26 29 → 2026-12-17 303（+274）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c8501ea52481` · [字段定义](../../DATASET.md)*
