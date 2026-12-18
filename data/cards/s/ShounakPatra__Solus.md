# ShounakPatra/Solus

⭐ 36 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ShounakPatra/Solus) · 个人维护

**Android 离线 AI 工作室：语音、图像生成、RAG 与本地 API 全离线**

面向 Android 11+（ARM64-v8a）的本地 AI 应用，将多引擎模型运行栈打包进原生 Kotlin + C++ + Rust 应用：llama.cpp（Vulkan）、LiteRT-LM（Hexagon/MediaTek NPU）、ONNX Runtime 与内置 Rust Candle 核心，支持 6 种模型格式。功能覆盖免手操离线语音（Silero VAD + Whisper + TinyVoca TTS、支持打断）、聊天内 512×512 ONNX 图像生成、Rust JNI 加速的 PDF/DOCX 本地 RAG 与来源引用、OpenAI 兼容本地 API 服务器（默认 localhost，可开 LAN）。模型通过应用内 Model Manager 按需下载或从 Hugging Face 导入，声明零遥测、零账户。提供签名 APK，也可从源码构建。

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

- 6 种模型格式（.gguf/.litertlm/.task/.onnx/.safetensors/.tflite）跨 4 个引擎运行
- 免手操离线语音：Silero VAD + Whisper STT + TinyVoca TTS，支持 barge-in 打断
- Rust JNI 引擎本地索引 PDF/DOCX，带 Sources 引用与跨会话 Workspace
- 内置 OpenAI 兼容本地 API 服务器（chat/completions、models、embeddings，SSE 流式）

## 适用场景

- 无网络/飞行模式下在手机上进行对话与语音交互
- 离线查询本地 PDF 与 DOCX 文档内容
- 在聊天中直接生成 512×512 图像并导出图库
- 将手机作为局域网内的本地 AI API 服务器供其他工具调用

## 场景标签

`语音 Agent` `图像生成` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: **ChatGPT-style Offline Voice · 512×512 Image Gen · NPU + Vulkan · Rust RAG · Free Local API · Zero Paywalls**
> L44: Most Android local LLM apps wrap a single runtime in a basic chat list — and lock voice mode or a local API server 
> L48: - **⚡ Multi-Runtime + Hardware NPU & Vulkan:** Run **6 model formats** (`.gguf`, `.litertlm`, `.task`, `.onnx`, `.s

## 星数曲线

```mermaid
xychart-beta
    title "ShounakPatra/Solus 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 18 --> 37
    line [19, 22, 27, 28, 32, 36, 36]
```

2026-12-07 19 → 2026-12-18 36（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b21f43d69336` · [字段定义](../../DATASET.md)*
