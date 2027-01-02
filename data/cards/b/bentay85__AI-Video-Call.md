# bentay85/AI-Video-Call

⭐ 5 · GDScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bentay85/AI-Video-Call) · 个人维护

**本地 GPU 上运行的 3D 虚拟人实时语音视频通话应用**

基于 Godot 的 Windows 桌面应用，用户提供麦克风/摄像头与 3D 虚拟人进行约 0.8 秒延迟的实时对话，可打断、可唇形同步。管线由 Silero VAD、Cohere Transcribe 2 语音转写、Qwen4-35B-A3B 本地语言模型、Kokoro 82M 语音合成组成，后端用 Python 与 llama.cpp 运行模型。要求 NVIDIA 16 GB 显存、32 GB 内存、35 GB 磁盘。支持 7 种语言对话、网页搜索、MCP 工具服务器；应用内 Setup 页自动下载全部模型与依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全管线本地运行：VAD、语音转写、LLM、TTS 均在本机 GPU 上
- 峰值约 15 GB 显存，支持打断与逐音素唇形同步
- 摄像头/屏幕/图像输入的多模态对话，7 种语言同声回答
- 内置 Setup 页一键下载 uv、llama.cpp、CUDA 12 与全部模型

## 适用场景

- 在本地 PC 上与 3D 虚拟人进行语音视频对话
- 让虚拟人看摄像头画面或屏幕内容并讨论
- 通过 MCP 服务器把虚拟人接入智能家居等工具

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **Real-time voice and video calls with a talking 3D avatar, running entirely on your own PC.**
> L20: - **Natural conversation.** Just talk. The avatar answers in about 0.8 seconds,
> L58: are made with Godot; a Python backend and llama.cpp run the models.

## 星数曲线

```mermaid
xychart-beta
    title "bentay85/AI-Video-Call 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2027-01-01 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a7434a141720` · [字段定义](../../DATASET.md)*
