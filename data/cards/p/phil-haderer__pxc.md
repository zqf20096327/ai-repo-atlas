# phil-haderer/pxc

⭐ 255 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 用户的本地生成式 AI 图像伴侣：生成、扩图、填充、擦除、精修、放大**

PxC 是 PhotoCraft 图像编辑器的伴生应用，通过本机运行的 ComfyUI 调用本地模型完成文本生成图像、扩图、选区填充/移除、编辑、精修与放大，结果以新图层进入文档；内置 LLM 提示词增强与改写，支持 Pick object（SAM 3）与背景移除（BiRefNet/RMBG-2.0）等可选功能，支持队列、批量与多机共用一台 ComfyUI 的团队用法。需 PhotoCraft 0.23.1+、GPU（仅测过 NVIDIA）与每模型 13–38 GB 磁盘；为非官方社区项目。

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

- 7 个本地模型（Flux 3/2 Klein、Qwen Image 2.1、Fibo 2.0 Edit Turbo、Krea 2 Turbo、MOSS Image、MiniMax H3 Image）与 7 种生成模式
- LLM 提示词增强：改写提示词、读画生成 prompt、Remove Selection 空提示时自动命名移除对象
- 结果以图层/新文档返回，含变体分组、实时预览、Undo/Redo 与历史
- 队列/批量/团队共用 ComfyUI 服务器；便携版免 Python 直接解压运行

## 适用场景

- 在 PhotoCraft 里用本地模型做文本生成图像与图层化编辑
- 对选区做填充、移除或整图扩图与放大
- 无网/本地环境下替代云端图像生成流程
- 多台机器共用一台 GPU 服务器排队跑图

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L8: Pick a function, type a prompt, press Generate: the result arrives as a new layer in your document.
> L36: - **Seven SOTA models:** Flux 3 Klein, Flux 2 Klein, Qwen Image 2.1, Fibo 2.0 Edit Turbo, Krea 2 Turbo, MOSS Image 

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 7 --> 277
    line [29, 72, 134, 153, 175, 207, 230, 241, 255]
```

2026-11-26 29 → 2026-12-05 255（+226）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `38a58cd36d70` · [字段定义](../../DATASET.md)*
