# vladmandic/sdnext

⭐ 7,413 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vladmandic/sdnext) · [官网](https://vladmandic.github.io/sdnext/) · 个人维护

**多后端扩散模型的图像视频生成 WebUI**

SD.Next 是用于扩散模型图像与视频生成、编辑和处理的一体化 Web 界面。工作流覆盖文生图、图生图、文生视频、inpaint/outpaint、LoRA/ControlNet 引导、打标与放大插值等；内置安装器自动管理依赖与更新，模型可从参考目录自动下载并自动检测。通过 SDNQ 量化与 CPU/GPU offloading 适配显存；支持 REST API 与 Python/JavaScript CLI 自动化，提供 Chat 会话与快照。安装方式为 git clone 后运行启动脚本，另有 Windows Launcher exe。基于 AUTOMATIC1111 WebUI 与 HuggingFace Diffusers 代码库。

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

- 支持文本/图像到图像与视频的生成、编辑、打标、放大等完整工作流
- 覆盖 NVIDIA CUDA、AMD ROCm/ZLUDA、Intel OneAPI、OpenVINO、Apple MPS 与 CPU 多平台后端
- 内置安装器管理依赖更新，模型参考目录支持自动下载与自动检测
- 提供 REST API 与 Python/JavaScript CLI 自动化及 Chat 会话功能

## 适用场景

- 在本地多种 GPU 或 CPU 环境运行扩散模型生成图像视频
- 需要 inpaint/outpaint、ControlNet 引导等图像精修流程
- 批量打标、放大、插值、上色等图像处理任务
- 通过 REST API 将图像生成集成到自动化流程

## 场景标签

`图像生成` `视频生成` `图像视频处理` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: SD.Next is a state-of-the-art open-source web interface for generating and editing images and video with a wide rang
> L35: - **Generate and edit:** Create **images** or **videos** from text or images; *edit, inpaint, outpaint, refine, det

## 星数曲线

```mermaid
xychart-beta
    title "vladmandic/sdnext 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7376 --> 7415
    line [7379, 7381, 7384, 7385, 7384, 7385, 7381, 7383, 7386, 7387, 7388, 7391, 7396, 7397, 7396, 7398, 7399, 7400, 7402, 7403, 7405, 7411, 7412]
```

2026-11-25 7,379 → 2026-12-24 7,412（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d05f0c57e81c` · [字段定义](../../DATASET.md)*
