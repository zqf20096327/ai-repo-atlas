# Woolverine94/biniou

⭐ 1,156 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Woolverine94/biniou) · 个人维护

**本地自托管的生成式 AI WebUI：在个人电脑上生成多媒体内容**

面向本地部署的多模态生成式 AI WebUI，基于 Hugging Face 与 gradio 构建。文本侧提供 llama-cpp 聊天机器人、Llava 多模态、Whisper 语音转文字、nllb 翻译等模块；图像侧覆盖 Stable Diffusion 系列、ControlNet、IP-Adapter、人脸修复与超分辨率；音频侧含 MusicGen、Bark 等；另有视频与 3D 生成模块。模块间可传递输出作为输入，支持通过 WebUI 控制面板管理更新、认证与网络访问，界面提供英/法/繁中。最低 8GB RAM 即可运行，可不配独立 GPU，部署并下载模型后可离线工作。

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

- 文本/图像/音频/视频/3D 生成模块，30+ 种生成能力
- llama-cpp 聊天模块支持 .gguf 模型，含 Llava 多模态与 Whisper 转写
- 最低 8GB RAM、无独立 GPU 可运行，部署后可离线使用
- 多发行版一键安装脚本与 Dockerfile，WebUI 支持英/法/繁中

## 适用场景

- 在没有独显的家用电脑上本地生成图像、音乐、语音和文本
- 本地部署离线可用的多模态 AI 工作站
- 用 ControlNet/IP-Adapter 等模块做图像生成与修改
- 通过模块间传递把一张图的输出接到另一个模块继续处理

## 场景标签

`聊天机器人` `图像生成` `视频生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7:  biniou is a self-hosted webui for several kinds of GenAI (generative artificial intelligence). You can generate mul
> L65: * **Text generation using :**
> L120:  - Powered by 🤗 Huggingface and gradio

## 星数曲线

```mermaid
xychart-beta
    title "Woolverine94/biniou 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-07"]
    y-axis "stars" 1151 --> 1157
    line [1152, 1153, 1154, 1153, 1154, 1155, 1154, 1155, 1156, 1156]
```

2026-11-07 1,152 → 2026-12-07 1,156（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `fcfa94bf41ee` · [字段定义](../../DATASET.md)*
