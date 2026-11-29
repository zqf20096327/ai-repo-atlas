# Woolverine94/biniou

⭐ 1,156 · Python · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/Woolverine94/biniou) · 个人维护

**自托管的本地生成式 AI WebUI：文本/图像/音频/视频/3D 生成**

biniou 是一个自托管的生成式 AI WebUI，集成 30 多个模块：基于 llama-cpp 的聊天机器人与 Llava 多模态对话、Whisper 语音转文字、NLLB 翻译、Stable Diffusion/Flux 系图像生成与修改、MusicGen/Bark 音频生成、AnimateDiff 等视频生成、Shap-E 3D 生成。定位为在本地计算机运行、无需独立 GPU（最低 8GB RAM），部署并下载模型后可离线工作。通过各发行版一键安装脚本、Windows exe 或 Docker 部署，WebUI 支持英/法/繁中，内置模型管理、模块间输出接续与认证/网络控制面板。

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

- 覆盖文本、图像、音频、视频、3D 五类生成共 30+ 模块
- 模块间可互传：一个模块的输出可作为另一模块的输入
- 支持 CUDA、实验性支持 ROCm，并可仅用 CPU/8GB RAM 运行
- WebUI 内置控制面板：更新、认证、网络访问与在线分享一键管理

## 适用场景

- 在没有独立 GPU 的本地电脑上运行多种生成式 AI
- 本地离线环境生成图像、音乐、语音与视频内容
- 用 WebUI 统一管理 GGUF 聊天模型和 Stable Diffusion/Flux 模型
- 把图像生成结果直接送入放大、修复或图生视频模块

## 场景标签

`聊天机器人` `图像生成` `视频生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7:  biniou is a self-hosted webui for several kinds of GenAI (generative artificial intelligence). You can generate mul
> L67: * **Text generation using :**
> L122:  - Powered by 🤗 Huggingface and gradio

## 星数曲线

```mermaid
xychart-beta
    title "Woolverine94/biniou 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 1149 --> 1157
    line [1152, 1151, 1150, 1151, 1152, 1153, 1154, 1153, 1154, 1155, 1154, 1155, 1156, 1156]
```

2026-10-27 1,152 → 2026-11-29 1,156（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2bbb7b05c598` · [字段定义](../../DATASET.md)*
