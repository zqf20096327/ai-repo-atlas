# janik96v/firn-local-ai

⭐ 10 · Kotlin · Apache-2.0 · 推送 2026-11-07 · [GitHub](https://github.com/janik96v/firn-local-ai) · 个人维护

**Android 离线 AI 助手：本地运行 GGUF 模型并提供 OpenAI 兼容 API**

面向 Android 的本地 AI 应用：通过 llama.cpp 在设备上运行 GGUF 模型，提供聊天、视觉多模态、whisper.cpp 语音转写、带工具调用与持久记忆的端侧 Agent，以及 OpenAI 兼容的 HTTPS API 服务器（Ed25519 认证、QR 码配对）。无云端依赖，GPU 加速限于 Adreno OpenCL 后端，其他硬件自动回退 CPU。需从源码构建（Android Studio + NDK），设备要求 arm64、API 28+、4GB 以上内存。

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

- llama.cpp 端侧运行 GGUF 模型，Adreno OpenCL GPU 加速
- 内置 OpenAI 兼容 REST API 服务器（/v1/chat/completions，流式输出）
- 端侧 Agent：工具调用、MCP 客户端、持久记忆与技能系统
- whisper.cpp 本地语音转写与 mtmd 多模态视觉

## 适用场景

- 手机离线运行本地大模型对话与文档问答
- 把手机作为局域网内 OpenAI 兼容 AI 服务器供其他工具接入
- 端侧 Agent 执行工具调用并跨会话记忆用户信息

## 场景标签

`AI 助手` `推理引擎` `语音识别` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L7: **On-device AI for Android — LLM, vision, speech, and agent capabilities, all running locally on your phone.**
> L11: firn runs GGUF models entirely on-device via llama.cpp with GPU acceleration. It provides a built-in chat UI, speec
> L227: firn is the first **polished Android app** that turns your phone into a portable AI server — usable as an Ollama r

## 星数曲线

```mermaid
xychart-beta
    title "janik96v/firn-local-ai 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9721fed1b6c0` · [字段定义](../../DATASET.md)*
