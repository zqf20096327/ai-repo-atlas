# phil-haderer/pxc

⭐ 175 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**为 PhotoCraft 图像编辑器提供本地生成式 AI 功能的伴生应用**

PxC 是 PhotoCraft 图像编辑器的伴生桌面应用，通过本地运行的 ComfyUI 调用扩散模型，提供文生图、扩展画布、填充选区、移除选区、编辑、细化与放大七种生成模式，结果以新图层形式返回 PhotoCraft 文档。内置 7 个本地模型与 83 个文生图风格提示词，可让文本模型改写提示词、描述画布与把涂鸦转为提示词。支持团队共用一台 ComfyUI 服务器。需 GPU 至少 8 GB VRAM，每个模型占 13–19 GB 以上磁盘。Windows 与 Linux 提供安装脚本。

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

- 七种生成模式：文生图/扩展/填充/移除/编辑/细化/放大，结果作为新图层返回
- 内置 7 个本地模型，一键 Download missing files 自动归位 ComfyUI 模型文件
- LLM 辅助：改写提示词、描述画布与参考图、把涂鸦转为提示词
- 团队模式：多台 PxC 指向同一 ComfyUI 服务器并显示队列

## 适用场景

- 在 PhotoCraft 中用本地模型做图层的填充、移除与扩展
- 离线环境下进行文生图与图像编辑工作流
- 团队共用一台 GPU 服务器跑 ComfyUI 排队生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L8: Pick a function, type a prompt, press Generate: the result arrives as a new layer in your document.
> L29: - **Seven SOTA models:** Flux 3 Klein, Flux 2 Klein, Qwen Image 2.1, Fibo 2.0 Edit Turbo, Krea 2 Turbo, MOSS Image 

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 15 --> 189
    line [29, 72, 134, 153, 175]
```

2026-11-26 29 → 2026-11-30 175（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ffbab34b2123` · [字段定义](../../DATASET.md)*
