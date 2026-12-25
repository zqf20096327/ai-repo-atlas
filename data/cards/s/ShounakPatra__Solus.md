# ShounakPatra/Solus

⭐ 44 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ShounakPatra/Solus) · 个人维护

**Android 离线 AI 工作室：语音对话、图像生成、本地 RAG 与 API**

面向 Android 的本地 AI 应用，无需联网即可运行：Silero VAD + Whisper 组成免提交互语音（含 TinyVoca 神经 TTS 与实时逐词高亮），聊天中内联生成 512×512 图像，Rust JNI 引擎索引 PDF/DOCX 构建本地 RAG 知识库，并提供 OpenAI 兼容的本地 API 服务器（/v1/chat/completions 等）。支持 6 种模型格式跨 llama.cpp、LiteRT-LM、ONNX Runtime 与 Rust Candle 四个运行时，Qualcomm Hexagon 与 MediaTek NPU 硬件加速。模型经应用内 Model Manager 按需下载，APK 保持精简；要求 Android 11+、arm64-v8a，可下载 APK 或从源码构建。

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

- 多运行时支持 6 种模型格式（.gguf/.litertlm/.task/.onnx/.safetensors/.tflite）
- 免提离线语音：Silero VAD + Whisper STT + TinyVoca TTS，支持打断
- Rust JNI 引擎本地索引 PDF/DOCX 的 RAG 与跨聊天 Workspaces
- 免费 OpenAI 兼容本地 API 服务器，支持 SSE 流式与 LAN bearer token

## 适用场景

- 无网络环境下在手机上进行语音 AI 对话
- 在聊天中本地生成 512×512 图像并存入相册
- 把手机作为局域网内私有 AI 服务器供 Termux/Obsidian 调用
- 离线索引文档并跨聊天检索引用来源

## 场景标签

`语音 Agent` `图像生成` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The All-in-One Offline AI Studio for Android.
> L83: - **⚡ Multi-Runtime + Hardware NPU & Vulkan:** Run **6 model formats** (`.gguf`, `.litertlm`, `.task`, `.onnx`, `.s

## 星数曲线

```mermaid
xychart-beta
    title "ShounakPatra/Solus 星数(近 11 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 46
    line [19, 22, 27, 28, 32, 36, 37, 39, 40, 43, 44]
```

2026-12-07 19 → 2026-12-25 44（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `54af69a9119d` · [字段定义](../../DATASET.md)*
