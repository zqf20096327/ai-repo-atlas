# phil-haderer/pxc

⭐ 289 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 加 Photoshop 式本地生成 AI 的伴随应用**

PhotoCraft 图像编辑器的伴随应用：通过本机运行的 ComfyUI 调用模型，在文档中以新图层返回结果，支持文本生图、版式生图、扩图、填充、移除、编辑、精修与放大八种模式，内置 Ideogram 4.6、Qwen Image 2.1、Flux 系列等十个模型及自有模型文件加载。附带 LLM 提示词改写、SAM 3/RMBG 抠图、队列批量与多人共用 ComfyUI 服务器。支持 Windows、Linux 与 macOS（beta），需 Python 3.10+，另有免安装的 Windows 便携版。为非官方社区项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 八种生成模式（生图/扩图/填充/移除/编辑/精修/放大等），结果以图层返回
- 十个内置模型，支持自有 SD 1.5/SDXL/GGUF 模型文件
- LLM 提示词改写与画布描述，SAM 3/RMBG-3.0 点击抠图
- 队列批量处理与多端共用一台 ComfyUI 服务器的团队用法

## 适用场景

- 在 PhotoCraft 里用提示词做填充、移除、扩图等修图操作
- 用本地 GPU 离线生成图片并以图层方式继续编辑
- 多台机器共用一台高性能 ComfyUI 服务器排队出图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L68: - **Ten SOTA models:** the newly released Ideogram 4.6, Qwen Image 2.1, Krea 2 Turbo, MOSS Image, MiniMax H3 Image,

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 3 --> 315
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289]
```

2026-11-26 29 → 2026-12-13 289（+260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `fede7fffc6ed` · [字段定义](../../DATASET.md)*
