# ShounakPatra/Solus

⭐ 45 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ShounakPatra/Solus) · 个人维护

**100% 离线 Android AI 工作室：本地语音、图像生成、NPU 加速与 RAG**

以原生 Kotlin + C++ + Rust 构建的 Android 应用，将多引擎本地 AI 栈整合到手机端：免提语音模式（Silero VAD + Whisper STT + TinyVoca TTS）、聊天内 512×512 ONNX 图像生成、支持 6 种模型格式（.gguf/.litertlm/.task/.onnx/.safetensors/.tflite）的 4 个运行时、Rust JNI 加速的离线 RAG（PDF/DOCX）以及 OpenAI 兼容本地 API 服务器。面向 Android 11+ ARM64 设备用户，所有功能免费解锁，零遥测、零账号。模型经应用内 Model Manager 按需下载；也可从源码构建。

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

- 4 个运行时支持 6 种模型格式，含 Qualcomm Hexagon 与 MediaTek NPU 及 Vulkan GPU
- 免提离线语音：Silero VAD + Whisper 转写 + TinyVoca TTS，支持 barge-in 打断
- Rust JNI 引擎离线索引 PDF/DOCX 构建 RAG 知识库，附带来源引用
- 内置 OpenAI 兼容本地 API 服务器（/v1/chat/completions 等）供局域网工具调用

## 适用场景

- 飞行模式/无网络环境下用语音与本地模型对话
- 在手机上离线查询 PDF 与 DOCX 文档
- 把手机作为局域网内的本地 AI 服务器供 Obsidian/Termux 等工具接入
- 在聊天中直接离线生成 512×512 图像

## 场景标签

`语音 Agent` `图像生成` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The All-in-One Offline AI Studio for Android.
> L7: **ChatGPT-style Offline Voice · 512×512 Image Gen · NPU + Vulkan · Rust RAG · Free Local API · Zero Paywalls**
> L60: Most Android local LLM apps wrap a single runtime in a basic chat list — and lock voice mode or a local API server 

## 星数曲线

```mermaid
xychart-beta
    title "ShounakPatra/Solus 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 47
    line [19, 22, 27, 28, 32, 36, 37, 39, 40, 43, 44, 45]
```

2026-12-07 19 → 2026-12-26 45（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `29cfbbf256f0` · [字段定义](../../DATASET.md)*
