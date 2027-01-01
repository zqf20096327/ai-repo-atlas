# phil-haderer/pxc

⭐ 375 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 加本地生成式 AI 的配套应用：文生图与编辑**

运行在用户自己电脑上的 PhotoCraft 配套窗口应用，通过 ComfyUI 调用本地模型，提供 11 种生成模式：文生图、布局生图、扩展、选区填充、移除、换背景、协调、编辑、精修、变体与放大，结果以新图层形式回到文档。支持 Ideogram、Qwen Image、Flux、MiniMax 等多个模型，内置 LLM 提示词增强与抠图模型，仅在本地 GPU 上运行。安装分 Windows/Linux/macOS 三条路径，需先具备 ComfyUI。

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

- 11 种生成模式，结果以新图层返回 PhotoCraft 文档
- 仅本地模型，经 ComfyUI 在用户 GPU 上运行
- 内置提示词增强 LLM 与 4 个抠图模型（BiRefNet/RMBG/SAM 3）
- 支持 extra_model_paths.yaml 中的模型目录与自定义 checkpoint

## 适用场景

- 在 PhotoCraft 里用文字提示生成或扩展图像
- 选区局部填充、移除对象或替换背景
- 为老照片做放大与精修

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L123: - **Supported models:** local only, they run in ComfyUI on your GPU.
> L140: - **Eleven generation modes** (what each does, with tips: Functions at a glance):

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7313241c3798` · [字段定义](../../DATASET.md)*
