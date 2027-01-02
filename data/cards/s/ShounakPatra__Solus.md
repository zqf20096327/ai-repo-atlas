# ShounakPatra/Solus

⭐ 51 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ShounakPatra/Solus) · 个人维护

**100% 离线的 Android 本地 AI 工作室：语音、图像生成、RAG 与本地 API**

面向 Android 11+（ARM64-v8a）设备的全离线 AI 应用：免手操作语音模式（Silero VAD + Whisper STT + TinyVoca TTS，支持打断）、聊天内 512×512 ONNX 图像生成、6 种模型格式经 llama.cpp / LiteRT-LM / ONNX Runtime / Rust Candle 四引擎运行，Rust JNI 引擎本地索引 PDF/DOCX 做 RAG，并提供 OpenAI 兼容本地 API 服务器（SSE 流式）。零遥测、无账号，模型经应用内 Model Manager 按需下载；可下载签名 APK，也可从源码构建。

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

- 6 种模型格式（.gguf/.litertlm/.onnx 等）跨 4 个本地推理引擎
- 免手离线语音：Silero VAD + Whisper + TinyVoca TTS，支持 barge-in 打断
- Rust JNI 离线 RAG，索引 PDF/DOCX 并输出来源引用
- OpenAI 兼容本地 API 服务器（/v1/chat/completions 等），支持 LAN + bearer token

## 适用场景

- 无网络/飞行模式下在手机上对话与语音交互
- 离线生成 512×512 图像并导出图库
- 本地查询 PDF/DOCX 文档并获取来源引用
- 把手机作为局域网内的本地 AI API 服务器供 Obsidian/Termux 等工具调用

## 场景标签

`语音 Agent` `图像生成` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: ### The All-in-One Offline AI Studio for Android.
> L61: Most Android local LLM apps wrap a single runtime in a basic chat list — and lock voice mode or a local API server 
> L65: - **⚡ Multi-Runtime + Hardware NPU & Vulkan:** Run **6 model formats** (`.gguf`, `.litertlm`, `.task`, `.onnx`, `.s

## 星数曲线

```mermaid
xychart-beta
    title "ShounakPatra/Solus 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 54
    line [19, 22, 27, 28, 32, 36, 37, 39, 40, 43, 44, 45, 48, 51, 51]
```

2026-12-07 19 → 2027-01-02 51（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fc91f546c831` · [字段定义](../../DATASET.md)*
