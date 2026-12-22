# blorpleapp/blorple

⭐ 61 · Dart · MIT · 推送 2026-12-21 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 组织维护

**Android 离线本地 LLM 聊天应用：手机上跑 GGUF 模型**

基于 Flutter 的 Android 离线 AI 聊天应用与本地 LLM 运行器，改名自 PocketLLM Lite。支持通过 llama.cpp 在端侧运行 GGUF 模型、运行 LiteRT-LM bundle，或连接 Ollama、LM Studio、vLLM 及 OpenAI 兼容服务器。功能包括 PDF 文档问答（BM25+向量检索）、59 语言离线翻译、端侧语音听写与 Whisper 转录、Stable Diffusion 文生图、MCP 工具服务器、本地 OpenAI 兼容 API 服务。无账号、无广告、无分析 SDK。提供 APK 安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 端侧 llama.cpp 运行 GGUF 模型，支持 LiteRT-LM bundle 与远程 Ollama/vLLM/OpenAI 兼容端点
- 本地文档问答：关键词/语义/混合检索带来源引用，本地记忆与加密备份
- 端侧语音听写、Whisper 音频转录、59 语言 ML Kit 翻译、Stable Diffusion 文生图
- 内置本地 OpenAI 兼容服务器（/v1/chat/completions、/v1/embeddings）与网络策略网关

## 适用场景

- 在手机上无网络环境运行本地大模型聊天
- 对本地 PDF 文档做带引用的检索问答
- 连接自建的 Ollama 或 OpenAI 兼容服务器使用
- 在 Android 设备上做离线翻译和语音转录

## 场景标签

`聊天机器人` `文档问答` `语音识别` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L28: Blorple is a private, local-first offline AI chat app and local LLM runner for
> L3: **Offline AI chat app for Android. Run GGUF (llama.cpp) and LiteRT-LM models on your phone, or connect Ollama, LM St
> L204: verify it against `SHA256SUMS.txt`. Requires Android 7.0 (API 24) or newer.

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 34 --> 63
    line [36, 40, 42, 43, 44, 48, 49, 51, 52, 53, 54, 55, 57, 59, 61]
```

2026-12-03 36 → 2026-12-22 61（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `96f49cac22f4` · [字段定义](../../DATASET.md)*
