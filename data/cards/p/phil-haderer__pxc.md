# phil-haderer/pxc

⭐ 268 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**PhotoCraft 本地 AI 图像生成编辑伴侣，经 ComfyUI 运行**

PhotoCraft 图像编辑器的伴侣应用：选取功能、输入提示词后生成，结果以新图层返回文档。通过本机 ComfyUI 调用七个图像模型，提供文生图、扩图、填充、移除、编辑、精修、放大七种模式，并内置 LLM 重写提示词、SAM 3 点选对象、BiRefNet/RMBG-2.0 抠图、批处理与多机共享队列。仅支持 Windows 与 Linux（Mint 上测试），需 8 GB 以上 VRAM 的 NVIDIA GPU 与 PhotoCraft 0.23.1+。为非官方社区项目。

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

- 七种生成模式（文生图/扩图/填充/移除/编辑/精修/放大），结果作为新图层返回
- 内置 LLM 提示词增强与自动写提示，支持 Reroll 与 Describe Canvas
- 模型文件一键下载打包，支持 bf16/fp8/nvfp4/GGUF 自选文件与每模型自定义 LoRA
- 批处理与团队队列：多台 PxC 指向同一 ComfyUI 服务器

## 适用场景

- 在 PhotoCraft 中本地生成、扩图或填充选区而不上传图片
- 批量为整个文件夹的图片精修或放大
- 团队共用一台 GPU 服务器跑 ComfyUI 生成任务

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L36: - **Seven SOTA models:** Flux 3 Klein, Flux 2 Klein, Qwen Image 2.1, Fibo 2.0 Edit Turbo, Krea 2 Turbo, MOSS Image 
> L139: - **ComfyUI**: runs the AI models; leave it running while you work. Flux 2, Upscale with Flux 3 and the tiles opti

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 6 --> 291
    line [29, 72, 134, 153, 175, 207, 230, 241, 255, 258, 260, 262, 268, 268]
```

2026-11-26 29 → 2026-12-11 268（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `004d93f79ade` · [字段定义](../../DATASET.md)*
