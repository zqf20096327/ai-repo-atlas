# ShounakPatra/Solus

⭐ 40 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ShounakPatra/Solus) · 个人维护

**全离线 Android AI 工作室：语音、图像生成、NPU 推理与本地 RAG**

以原生 Kotlin + C++ + Rust 构建的 Android 应用，将多引擎本地 AI 栈打包为一体：llama.cpp（Vulkan GPU + ARM CPU）、LiteRT-LM（Qualcomm Hexagon 与 MediaTek NPU）、ONNX Runtime 与内置 Rust solus_candle 核心，支持 6 种模型格式。功能覆盖免手离线语音（Silero VAD + Whisper + TinyVoca TTS）、聊天内 512×512 图像生成、Rust 加速的文档 RAG、OpenAI 兼容本地 API 服务器。需 Android 11+ 与 arm64-v8a 设备，模型经内置 Model Manager 按需下载。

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

- 6 种模型格式跨 4 个本地推理引擎运行，含 Hexagon/MediaTek NPU 与 Vulkan 加速
- 免手离线语音模式：Silero VAD + Whisper 转写 + TinyVoca TTS，支持打断
- 聊天内 512×512 离线图像生成（ONNX 流模型）与 Rust 加速 PDF/DOCX RAG
- 提供 OpenAI 兼容本地 API 服务器（/v1/chat/completions 等，SSE 流式）

## 适用场景

- 无网络环境下在手机上运行大模型对话与语音助手
- 本地索引 PDF/DOCX 文档做离线知识库检索问答
- 把手机作为局域网内 OpenAI 兼容 API 服务器供其他工具调用

## 场景标签

`语音 Agent` `图像生成` `RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The All-in-One Offline AI Studio for Android.
> L73: Most Android local LLM apps wrap a single runtime in a basic chat list — and lock voice mode or a local API server 
> L77: - **⚡ Multi-Runtime + Hardware NPU & Vulkan:** Run **6 model formats** (`.gguf`, `.litertlm`, `.task`, `.onnx`, `.s

## 星数曲线

```mermaid
xychart-beta
    title "ShounakPatra/Solus 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 17 --> 42
    line [19, 22, 27, 28, 32, 36, 37, 39, 40]
```

2026-12-07 19 → 2026-12-22 40（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dbbae092655a` · [字段定义](../../DATASET.md)*
