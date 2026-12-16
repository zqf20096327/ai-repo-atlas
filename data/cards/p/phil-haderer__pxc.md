# phil-haderer/pxc

⭐ 297 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 用户的本地生成式 AI 图像编辑伴侣应用**

PxC 是 PhotoCraft 的伴侣应用，通过本地 ComfyUI 在自有 GPU 上运行图像模型，为 PhotoCraft 文档提供文生图、扩展、填充、移除、编辑与放大等生成功能，结果以新图层返回。内置十种模型与八种生成模式，集成 LLM 提示词增强与画布描述，支持批量、队列与多机团队共享一台 ComfyUI 服务器。提供 Windows/Linux/macOS（beta）版本，Windows 有免 Python 的便携版。为非官方社区项目，与 PhotoCraft 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八种生成模式：文生图、Layout to Image、扩展、填充、移除、编辑、精修、放大
- 本地运行于 ComfyUI，支持自有 SD 1.5/SDXL 等模型文件与自定义 LoRA
- LLM 提示词增强、Reroll prompt 与 Describe Canvas
- 队列、批处理与团队共享 ComfyUI 服务器模式

## 适用场景

- 在 PhotoCraft 中用本地模型做填充、移除与扩图
- 画师只画草图，由模型生成完整图像
- 团队多人共用一台高性能机器跑 ComfyUI 生成任务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L68: - **Ten SOTA models:** the newly released Ideogram 4.6, Qwen Image 2.1, Krea 2 Turbo, MOSS Image, MiniMax H3 Image,

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3 --> 323
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297]
```

2026-11-26 29 → 2026-12-16 297（+268）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `daad3705e629` · [字段定义](../../DATASET.md)*
