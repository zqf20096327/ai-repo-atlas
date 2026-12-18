# blorpleapp/blorple

⭐ 55 · Dart · MIT · 推送 2026-12-17 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 组织维护

**Android 离线 AI 聊天应用：手机本地运行 GGUF 模型**

本地优先的 Android 离线 AI 聊天应用与本地 LLM 运行器，支持 arm64-v8a/x86_64 设备。通过 llama.cpp 在手机上运行量化 GGUF 模型，或运行 LiteRT-LM 包，也可连接 Ollama、LM Studio、vLLM 及任意 OpenAI 兼容端点。功能包括 PDF 问答检索、59 种语言离线翻译、设备端 Whisper 语音转录、Stable Diffusion 文生图、SKILL.md 技能、MCP 工具服务器接入，以及带策略网关与审计日志的网络管控。无账号、无订阅、无广告，MIT 许可。无 Play Store 上架，通过 GitHub 发布 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端运行 GGUF（llama.cpp）与 LiteRT-LM 模型，支持从 Hugging Face 搜索并哈希校验下载
- 关键词/语义/混合检索（BM25+向量）的本地 PDF 问答与来源引文
- 设备端 Whisper 语音转录与 ML Kit 59 语言离线翻译
- Strict Offline Mode 一键阻断非回环流量，网络连接经策略网关并留审计日志

## 适用场景

- 在无网络环境下在手机上与本地模型对话
- 对本地 PDF 文档做带引文的离线问答检索
- 离线翻译文本与相机取景内容
- 接入自有 Ollama 或 OpenAI 兼容服务器使用远程模型

## 场景标签

`聊天机器人` `文档问答` `图像生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L27: Blorple is a private, local-first offline AI chat app and local LLM runner for
> L29: `.gguf` models on-device with `llama.cpp` or `.litertlm` bundles with LiteRT-LM,
> L190: verify it against `SHA256SUMS.txt`. Requires Android 7.0 (API 24) or newer.

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 35 --> 56
    line [36, 40, 42, 43, 44, 48, 49, 51, 52, 53, 54, 55, 55]
```

2026-12-03 36 → 2026-12-18 55（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3c255a8c9c65` · [字段定义](../../DATASET.md)*
