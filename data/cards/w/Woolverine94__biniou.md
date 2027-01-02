# Woolverine94/biniou

⭐ 1,160 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Woolverine94/biniou) · 个人维护

**自托管的本地生成式 AI WebUI：文/图/音/视频/3D 多模块生成**

biniou 是一个自托管的生成式 AI WebUI，通过模块化界面在本地计算机上运行 30 余种生成模块：文本（llama-cpp 聊天、Llava 多模态、Whisper 语音转文字、nllb 翻译）、图像（Stable Diffusion/ControlNet/IP-Adapter/GFPGAN 等）、音频（MusicGen/Bark）、视频（AnimateDiff/Stable Video Diffusion）与 3D（Shap-E）。面向希望在本地生成多媒体内容的用户，提供一键安装脚本、Windows exe、Homebrew 与 Dockerfile，8GB 内存、无独立 GPU 即可运行，部署后可离线工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖文本、图像、音频、视频、3D 五类生成模块
- 支持 CUDA/ROCm，且无独立 GPU、8GB 内存可运行
- 模块间可传递输出作为另一模块的输入
- WebUI 支持英/法/繁中，内置控制面板与模型管理

## 适用场景

- 在本地无 GPU 的电脑上生成图像和文本
- 离线环境下运行聊天机器人与语音转文字
- 一站式试用多种 Hugging Face 生成模型与 LoRA

## 场景标签

`聊天机器人` `图像生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7:  biniou is a self-hosted webui for several kinds of GenAI (generative artificial intelligence). You can generate mul
> L64: * **Text generation using :**
> L119:  - Powered by 🤗 Huggingface and gradio

## 星数曲线

```mermaid
xychart-beta
    title "Woolverine94/biniou 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-19", "2026-12-23", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1154 --> 1161
    line [1156, 1155, 1157, 1158, 1159, 1160, 1160]
```

2026-12-03 1,156 → 2027-01-02 1,160（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a254f38b0290` · [字段定义](../../DATASET.md)*
