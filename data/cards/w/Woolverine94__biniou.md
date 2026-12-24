# Woolverine94/biniou

⭐ 1,158 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Woolverine94/biniou) · 个人维护

**自托管 WebUI：本地生成文本/图像/音频/视频/3D 内容**

biniou 是一个自托管的生成式 AI WebUI，通过多个模块在本地计算机上生成多媒体内容并运行聊天机器人：文本生成（基于 llama-cpp 的聊天、Llava 多模态、Whisper 语音转文字、NLLB 翻译）、图像生成与修改（Stable Diffusion 系列、ControlNet、IP-Adapter、GFPGAN 等）、音频（MusicGen、Bark）、视频（AnimateDiff、Stable Video Diffusion）及 3D 物体（Shap-E）。支持 8GB RAM 且无独立 GPU 的机器运行，部署后可离线工作。提供各发行版一键安装脚本、Windows 安装包与 Dockerfile，依赖自动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖文本/图像/音频/视频/3D 五类生成模块
- 8GB RAM 起步，无需独立 GPU，可离线运行
- 支持 CUDA、ROCm（实验性）及 Vulkan/OpenBLAS 等 llama-cpp-python 优化
- 模块间可传递输出作为输入，WebUI 内置控制面板管理模型与实例

## 适用场景

- 在本地离线生成图像、音乐、视频等多媒体内容
- 本地运行 GGUF 量化模型聊天机器人
- 无独立 GPU 的机器上体验生成式 AI

## 场景标签

`聊天机器人` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L7:  biniou is a self-hosted webui for several kinds of GenAI (generative artificial intelligence). You can generate mul
> L63: * **Text generation using :**
> L118:  - Powered by 🤗 Huggingface and gradio

## 星数曲线

```mermaid
xychart-beta
    title "Woolverine94/biniou 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-13", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1153 --> 1159
    line [1154, 1155, 1156, 1155, 1157, 1158, 1158]
```

2026-11-25 1,154 → 2026-12-24 1,158（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `92482fe8e289` · [字段定义](../../DATASET.md)*
