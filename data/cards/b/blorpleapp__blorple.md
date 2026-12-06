# blorpleapp/blorple

⭐ 43 · Dart · MIT · 推送 2026-12-03 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 组织维护

**Android 本地离线 AI 聊天应用，端侧运行 GGUF 模型并保护隐私**

Flutter 编写的 Android 本地优先聊天应用：通过 llama.cpp/llamadart 在手机端侧运行 GGUF 模型，也可连接用户自控的 Ollama/LM Studio/vLLM 等 OpenAI 兼容服务器。功能覆盖流式对话、RAG 文档检索（BM25+向量）、端侧语音听写与 Whisper 转录、ML Kit 翻译、Stable Diffusion 文生图、工具调用与 MCP 服务器接入。无账号、无广告、无分析 SDK，并提供 Strict Offline Mode 阻断非回环流量。需 Android 7.0+，内存为运行模型的主要限制。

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

- 端侧 llama.cpp (GGUF) 推理及 Hugging Face GGUF 搜索下载
- 关键词/语义/混合 RAG 检索，附来源段落引用
- 端侧语音听写、Whisper 转录、ML Kit 59 语翻译、Stable Diffusion 文生图
- Strict Offline Mode 与网络策略网关及审计日志

## 适用场景

- 在手机上离线使用本地大模型对话与文档问答
- 通过 APK 无账号地使用注重隐私的 AI 聊天
- 连接自建 Ollama 或 OpenAI 兼容服务器进行对话
- 在端侧完成语音转录、拍照翻译和文生图

## 场景标签

`聊天机器人` `RAG` `文档问答` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L3: **Private AI that lives on your phone. A local-first AI chat app for Android.**
> L23: Blorple runs open language models on your Android phone and can also talk to
> L30: - **llama.cpp (GGUF):** on-device inference through
> L35: - **Remote servers:** Ollama (local or LAN), LM Studio,

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 35 --> 44
    line [36, 40, 42, 43]
```

2026-12-03 36 → 2026-12-06 43（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `91afc3220400` · [字段定义](../../DATASET.md)*
