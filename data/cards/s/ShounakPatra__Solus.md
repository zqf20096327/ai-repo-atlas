# ShounakPatra/Solus

⭐ 51 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ShounakPatra/Solus) · 个人维护

**100% 离线的 Android 本地 AI 应用：语音、图像生成与 RAG**

一款面向 Android 11+（ARM64-v8a）设备的本地 AI 工作室应用，提供免手操作的离线语音（Silero VAD + Whisper + TinyVoca TTS）、512×512 离线图像生成、跨多运行时（llama.cpp、LiteRT-LM、ONNX Runtime、Rust Candle）的 6 种模型格式加载、Rust 引擎驱动的本地 PDF/DOCX RAG，以及本地 OpenAI 兼容 API 服务器。模型经内置 Model Manager 按需下载，支持 Hexagon/MediaTek NPU 与 Vulkan 加速。提供 GitHub 签名 APK 安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 6 种模型格式（.gguf/.litertlm/.task/.onnx/.safetensors/.tflite），跨 4 个推理引擎
- 离线语音链路：Silero VAD + Whisper STT + TinyVoca TTS，支持 barge-in 打断
- Rust JNI 引擎本地索引 PDF/DOCX/笔记，RAG 带来源引用
- 本地 OpenAI 兼容 API 服务器（/v1/chat/completions 等），默认 localhost

## 适用场景

- 无网络环境下在手机上对话、语音交互和生成图像
- 离线查询手机里的 PDF 和 DOCX 文档内容
- 把手机作为局域网内的本地 AI 服务端接入其他工具

## 场景标签

`语音 Agent` `图像生成` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The All-in-One Offline AI Studio for Android.
> L60: Most Android local LLM apps wrap a single runtime in a basic chat list — and lock voice mode or a local API server 
> L64: - **⚡ Multi-Runtime + Hardware NPU & Vulkan:** Run **6 model formats** (`.gguf`, `.litertlm`, `.task`, `.onnx`, `.s

## 星数曲线

```mermaid
xychart-beta
    title "ShounakPatra/Solus 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 54
    line [19, 22, 27, 28, 32, 36, 37, 39, 40, 43, 44, 45, 48, 51, 51]
```

2026-12-07 19 → 2027-01-01 51（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `08668b474297` · [字段定义](../../DATASET.md)*
