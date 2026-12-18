# Jit-Roy/WeeLLM

⭐ 169 · Python · 推送 2026-12-11 · [GitHub](https://github.com/Jit-Roy/WeeLLM) · 个人维护

**给低显存机器流式运行大型扩散模型的推理库**

WeeLLM 以层流式方式运行大型扩散模型：根据可用显存动态决定驻留 GPU 的层数，其余层从存储逐层流式送入 GPU，实现无量化、4GB 级显存运行文生图/图像编辑/视频生成模型。提供 CLI（显式传入 VRAM/RAM 预算）、Python API（文生图、图生图、文生视频、图生视频、角色动画、GGUF 量化权重）与 ComfyUI 自定义节点扩展。README 给出 RTX 3050 上的基准表，并警告自回归/VLM 类模型在无量化流式下耗时不可行、云实例因磁盘 I/O 限制会变慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按显存预算动态驻留+逐层流式，无量化运行扩散模型
- 支持 30+ 图像生成、17+ 图像编辑与多个视频生成模型（SDXL/Flux/Qwen-Image/ERNIE-Image/Wan2.2 等）
- 提供 CLI、Python API 与 ComfyUI 自定义节点
- 支持 GGUF 量化权重边流式边反量化

## 适用场景

- 在 4GB 显存显卡上本地生成扩散模型图像
- 低显存环境下运行图像编辑与视频生成模型
- 把低显存流式推理接入 ComfyUI 工作流
- 在 Kaggle/Colab 笔记本中加载大型扩散模型

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L11: # Layer-streaming inference for large diffusion models — Under 4 GB VRAM, no quantization
> L13: WeeLLM dynamically streams text encoder and transformer layers to the GPU for massive models. Instead of forcing th
> L158: from weellm import WeeTextToImagePipeline

## 星数曲线

```mermaid
xychart-beta
    title "Jit-Roy/WeeLLM 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 156 --> 170
    line [157, 158, 159, 162, 163, 164, 165, 164, 165, 166, 167, 168, 169, 169]
```

2026-11-19 157 → 2026-12-18 169（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6308b3a36e6e` · [字段定义](../../DATASET.md)*
