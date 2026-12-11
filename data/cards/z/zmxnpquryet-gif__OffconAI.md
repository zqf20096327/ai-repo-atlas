# zmxnpquryet-gif/OffconAI

⭐ 10 · Kotlin · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/zmxnpquryet-gif/OffconAI) · [官网](https://zmxnpquryet-gif.github.io/OffconAI/) · 个人维护 · 中文 README

**安卓与桌面端本地离线 AI 工作区：在本机运行 LLM/视觉/语音**

本地优先的离线 AI 应用，覆盖 Android 24+ 与桌面端：通过内置 llama.cpp 或 LiteRT-LM 运行 GGUF 与 LiteRT 格式的文本、视觉和原生语音模型，提供设备端文档 RAG（PDF/DOCX/XLSX/PPTX，含 OCR）、带逐次审批的 MCP 工具调用、本地 Whisper STT/TTS，并暴露 Ollama/OpenAI 兼容 API（端口 11434）。对话凭据以 Android Keystore AES-256-GCM 加密，默认不联网、无遥测。安装方式为下载发布包或从源码构建（需 JDK 17/21、Android SDK 36、NDK 27）。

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

- 通过 llama.cpp/LiteRT-LM 在设备上运行 GGUF 与原生语音模型（LFM3 Omni）
- 设备端加密 RAG：FNV-1a 哈希嵌入 + 关键词混合重排，支持扫描件 OCR
- 内置 Ollama/OpenAI 兼容 API 服务器（端口 11434）与 MCP 工具调用
- 零遥测，对话与凭据 AES-256-GCM 加密存储

## 适用场景

- 在手机上离线运行自己的 GGUF 模型聊天
- 对本地 PDF/Office 文档做加密 RAG 问答
- 在无网络环境下使用语音识别与合成对话
- 在局域网内提供 OpenAI 兼容的本地模型接口

## 场景标签

`语音合成` `语音识别` `RAG` `OCR` · 领域:内容生成

## 证据(README 行号)

> L16:  Run GGUF language, vision and native voice models with llama.cpp or LiteRT-LM, add on-device document RAG and MCP 
> L15:  Offline LLM app for Android and desktop.
> L113: Download the latest release, allow installation from the browser or file manager, then choose a model in Model Man

## 星数曲线

```mermaid
xychart-beta
    title "zmxnpquryet-gif/OffconAI 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `9884c4360d6a` · [字段定义](../../DATASET.md)*
