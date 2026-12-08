# vladmandic/sdnext

⭐ 7,391 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/vladmandic/sdnext) · [官网](https://vladmandic.github.io/sdnext/) · 个人维护

**面向生成图像/视频创作者的一体化 Diffusion WebUI**

SD.Next 是一个开源 Web 界面，用于使用多种扩散模型生成与编辑图像和视频，支持文生图、图生图、文生视频、图生视频等工作流，并提供 LoRA、ControlNet、IP-Adapter、提示词增强等引导手段，以及打标、放大、插帧、上色等处理功能。内置安装器负责依赖管理与更新，支持 SDNQ 量化与 CPU/GPU 显存调配，可在 NVIDIA、AMD、Intel、Apple Silicon 及 CPU 等多种硬件配置上运行，提供桌面与移动端界面、多主题和多语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持文生图、图生图、文生视频、图生视频及 inpaint/outpaint 等编辑工作流
- 跨硬件运行：CUDA、ROCm、ZLUDA、Intel IPEX、OpenVINO、Apple MPS 与 CPU-only
- 内置安装器管理依赖与更新，支持 SDNQ 量化与显存 offloading
- 支持 LoRA、ControlNet、IP-Adapter 与自定义脚本扩展

## 适用场景

- 用文本或图像生成图片和视频并进行编辑精修
- 给图像批量打标、放大、插帧、上色
- 在 AMD/Intel/Apple 等非 CUDA 环境下运行扩散模型
- 通过队列调度批量生成任务

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: SD.Next is a state-of-the-art open-source web interface for generating and editing images and video with a wide rang
> L35: - **Generate and edit:** Create **images** or **videos** from text or images; *edit, inpaint, outpaint, refine, det
> L70: SD.Next supports a range of hardware, with GPU acceleration and CPU-only execution. Supported platforms include:

## 星数曲线

```mermaid
xychart-beta
    title "vladmandic/sdnext 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 7372 --> 7389
    line [7373, 7376, 7378, 7380, 7378, 7379, 7380, 7381, 7380, 7379, 7381, 7384, 7385, 7384, 7385, 7381, 7383, 7386, 7387, 7388, 7388]
```

2026-11-08 7,373 → 2026-12-08 7,388（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `202cc2416343` · [字段定义](../../DATASET.md)*
