# ShounakPatra/Solus

⭐ 45 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ShounakPatra/Solus) · 个人维护

**Android 离线 AI 工作室：语音、图像生成、RAG 与本地 API 全免费**

面向 Android 11+（ARM64-v8a）设备的全离线 AI 应用，以原生 Kotlin + C++ + Rust 构建。功能包括：Silero VAD + Whisper + TinyVoca 组成的免手离线语音模式、聊天内 ONNX 流模型的 512×512 图像生成、基于 Rust JNI 引擎的 PDF/DOCX 离线 RAG 与知识库，以及 OpenAI 兼容格式的本地 API 服务器。支持 6 种模型格式、4 种推理引擎，可在 Qualcomm Hexagon 与 MediaTek NPU 上加速。提供 APK 下载，模型经应用内 Model Manager 按需下载，声称零遥测、无账户。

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

- 免手离线语音模式（Silero VAD + Whisper STT + TinyVoca TTS，支持打断）
- 6 种模型格式跨 4 引擎运行，含 Hexagon/MediaTek NPU 与 Vulkan 加速
- Rust 引擎本地索引 PDF/DOCX 的 RAG 与跨聊天 Workspace
- 本地 OpenAI 兼容 API 服务器（/v1/chat/completions、/v1/embeddings）

## 适用场景

- 无网络环境下进行语音对话与图像生成
- 在手机上离线查询 PDF/DOCX 文档
- 将手机作为局域网内的本地 AI 服务端供其他工具调用

## 场景标签

`语音 Agent` `图像生成` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The All-in-One Offline AI Studio for Android.
> L62: Most Android local LLM apps wrap a single runtime in a basic chat list — and lock voice mode or a local API server 
> L66: - **⚡ Multi-Runtime + Hardware NPU & Vulkan:** Run **6 model formats** (`.gguf`, `.litertlm`, `.task`, `.onnx`, `.s

## 星数曲线

```mermaid
xychart-beta
    title "ShounakPatra/Solus 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 47
    line [19, 22, 27, 28, 32, 36, 37, 39, 40, 43, 44, 45, 45]
```

2026-12-07 19 → 2026-12-27 45（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `edd60d1b4d5e` · [字段定义](../../DATASET.md)*
