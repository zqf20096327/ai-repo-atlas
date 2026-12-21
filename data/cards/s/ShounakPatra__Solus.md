# ShounakPatra/Solus

⭐ 39 · C++ · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ShounakPatra/Solus) · 个人维护

**面向 Android 用户的100%离线本地 AI 工作室：语音、图像生成与 RAG**

以原生 Kotlin + C++ + Rust 构建的 Android 应用（Android 11+，ARM64-v8a），提供离线语音对话（Silero VAD + Whisper STT + TinyVoca TTS）、聊天内 512×512 图像生成、跨 6 种模型格式的多运行时推理（llama.cpp、LiteRT-LM、ONNX Runtime、自研 Rust Candle 核心）、Rust 加速的本地 RAG 文档索引（PDF/DOCX），以及 OpenAI 兼容的本地 API 服务器。模型经应用内 Model Manager 按需下载，无遥测、无账号、全部功能免费。提供签名 APK 与源码构建（Gradle + NDK + CMake）。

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

- 离线语音模式：Silero VAD + Whisper + TinyVoca TTS，支持 barge-in 打断与逐词高亮
- 6 种模型格式（.gguf/.litertlm/.task/.onnx/.safetensors/.tflite）跨 4 个引擎运行，支持 Hexagon/MediaTek NPU 与 Vulkan
- Rust JNI 引擎本地索引 PDF/DOCX，可选 potion-base-2M 嵌入，含来源引用与 Workspaces
- OpenAI 兼容本地 API 服务器（/v1/chat/completions、SSE 流式、/v1/embeddings），默认 localhost

## 适用场景

- 无网络环境下在手机上运行本地大模型进行对话与语音交互
- 离线查询手机上的 PDF/DOCX 文档内容
- 把手机作为局域网内的本地 AI 服务器供 Termux、Obsidian 等工具调用
- 不依赖云端在聊天中生成 512×512 图片

## 场景标签

`语音 Agent` `图像生成` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The All-in-One Offline AI Studio for Android.
> L59: - **🎙️ ChatGPT-Style Hands-Free Offline Voice:** Talk naturally with zero internet. **Silero VAD** listens locally,
> L63: - **🔌 Free Local OpenAI-Compatible API Server:** Turn your phone into a private local AI server (`/v1/chat/completi

## 星数曲线

```mermaid
xychart-beta
    title "ShounakPatra/Solus 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 17 --> 41
    line [19, 22, 27, 28, 32, 36, 37, 39]
```

2026-12-07 19 → 2026-12-21 39（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e4c6136ae159` · [字段定义](../../DATASET.md)*
