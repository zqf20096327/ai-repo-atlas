# phil-haderer/pxc

⭐ 316 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 用户接入本地 ComfyUI 生成式图像模型**

PhotoCraft 图像编辑器的伴侣应用，通过本机运行的 ComfyUI 调用本地模型，提供文生图、扩图、选区填充、移除、编辑与放大等八种生成模式，结果以新图层形式返回文档。支持十余个图像模型与 SAM 3/BiRefNet 等抠图模型，内置 LLM 提示词增强、三变体候选、批量队列与模型文件一键下载。要求 8 GB 以上 VRAM 的 GPU、PhotoCraft 0.23.1+ 与约 12–20 GB 模型磁盘空间；macOS 为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八种生成模式：文生图、扩图、选区填充/移除、编辑、精修、放大等
- 支持 Ideogram、Qwen Image、Flux、SAM 3 等本地模型，全部经 ComfyUI 在 GPU 上运行
- LLM 提示词增强：素描/涂鸦模式下由文本模型读图自动写提示词
- 模型文件一键按 ComfyUI 目录结构下载，多实例可共享同一 ComfyUI

## 适用场景

- 在设计工作中用本地模型替代 Photoshop 生成式填充与扩图
- 对图片选区做生成式修改、替换物体或换风格
- 批量处理整个文件夹的图像生成任务

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L65: - **Supported models:** local only, they run in ComfyUI on your GPU.
> L80: - **Eight generation modes** (what each does, with tips: Functions at a glance):

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1 --> 340
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303, 312]
```

2026-11-26 29 → 2026-12-18 312（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9589f8155884` · [字段定义](../../DATASET.md)*
