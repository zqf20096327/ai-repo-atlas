# phil-haderer/pxc

⭐ 323 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**为 PhotoCraft 提供本地生成式 AI 的伴随应用：文生图、填充、扩图、去物、编辑与放大**

基于 ComfyUI 的伴随应用，把文生图、Layout to Image、扩图、选区填充/移除、编辑、精修与放大八种生成模式接入 PhotoCraft 图像编辑器，结果以新图层返回。模型仅本地运行于 GPU 上的 ComfyUI，内置 LLM 提示词增强、三变体选择、参考图、批处理队列与模型文件下载器。需要 8 GB VRAM GPU、PhotoCraft 0.23.1+ 与 ComfyUI；macOS 为 beta。自称非官方社区项目，代码以 MIT 或 Apache-2.0 双许可提供。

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

- 八种生成模式：文生图、布局、扩图、填充、移除、编辑、精修、放大
- 模型仅本地运行在 ComfyUI，结果以新图层返回 PhotoCraft
- 内置 LLM 提示词增强，草图画板模式可读取手绘自动写提示词
- BiRefNet/RMBG/SAM 3 四模型抠图与点击选区

## 适用场景

- 在 PhotoCraft 中用本地模型做文生图与图像编辑
- 对选区做生成式填充、换装或移除对象
- 批量处理整个文件夹并从多个变体中挑选
- ComfyUI 可部署在局域网另一台机器上供 PxC 调用

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L81: - **Supported models:** local only, they run in ComfyUI on your GPU.

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 352
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303, 312, 316, 317, 319, 323]
```

2026-11-26 29 → 2026-12-22 323（+294）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2ce840afe99c` · [字段定义](../../DATASET.md)*
