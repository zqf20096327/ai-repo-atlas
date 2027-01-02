# vladmandic/sdnext

⭐ 7,425 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vladmandic/sdnext) · [官网](https://vladmandic.github.io/sdnext/) · 个人维护

**面向创作者的开源文生图/视频 WebUI**

SD.Next 是一个用于生成与编辑图像、视频的开源 Web 界面，基于扩散模型运行，覆盖文生图、图生图、文/图生视频、inpaint/outpaint、LoRA 与 ControlNet 引导、打标、放大、插帧、上色等流程，并提供 REST API 与 CLI 自动化。内置安装器负责依赖管理与更新，支持 SDNQ 量化与 CPU/GPU offload 调整内存占用；界面支持多主题、多语言及桌面/移动端。模型可从参考目录自动下载，也可自行添加并自动检测。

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

- 支持图像与视频生成、编辑、打标、后处理的完整工作流
- 覆盖 NVIDIA CUDA、AMD ROCm/ZLUDA、Intel IPEX、OpenVINO、Vulkan、Apple MPS 多后端
- 提供 CUDA/ROCm/IPEX/OpenVINO 的 Docker 容器配方
- REST API 与 Python/JavaScript CLI 自动化

## 适用场景

- 搭建本地文生图/文生视频工作流
- 批量打标、放大、上色等图像处理任务
- 通过 REST API 把生成流程接入自动化脚本
- 在 AMD/Intel/Apple Silicon 等非 NVIDIA 硬件上运行扩散模型

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: SD.Next is a state-of-the-art open-source web interface for generating and editing images and video with a wide rang
> L35: - **Generate and edit:** Create **images** or **videos** from text or images; *edit, inpaint, outpaint, refine, det
> L59: - **Generate:** Text-to-image, image-to-image, text-to-video, and image-to-video.

## 星数曲线

```mermaid
xychart-beta
    title "vladmandic/sdnext 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7379 --> 7427
    line [7383, 7386, 7387, 7388, 7391, 7396, 7397, 7396, 7398, 7399, 7400, 7402, 7403, 7405, 7411, 7412, 7413, 7414, 7416, 7419, 7422, 7423, 7423]
```

2026-12-03 7,383 → 2027-01-02 7,423（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `99f89981268e` · [字段定义](../../DATASET.md)*
