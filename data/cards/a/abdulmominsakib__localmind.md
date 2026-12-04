# abdulmominsakib/localmind

⭐ 357 · Dart · MIT · 推送 2026-12-02 · [GitHub](https://github.com/abdulmominsakib/localmind) · 个人维护 · 中文 README

**移动端本地 LLM 聊天应用：手机离线运行或接入自建推理服务**

基于 Flutter 的 Android/iOS 聊天客户端，可在设备上离线运行 GGUF 与 LiteRT 模型，也可连接 Ollama、LM Studio、OpenRouter、Requesty 及任意 OpenAI 兼容服务器，并内置 MCP 工具调用。功能覆盖模型下载管理、多服务器连接与健康监测、流式输出、STT/TTS、多模态附件、角色管理、本地存储与端到端加密的 S3 云同步。通过 App Store、Google Play 与 GitHub Releases 分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端离线运行 GGUF（llama.cpp via llamadart）与 LiteRT 模型
- 内置 MCP 工具支持，可接入本地/远程 MCP 服务器并按聊天粒度开关
- Android 本地 API：将已加载模型暴露为 OpenAI 兼容端点供其他应用调用
- 对话仅本地存储，可选端到端加密 S3 云同步；UI 支持 15 种语言

## 适用场景

- 手机离线运行本地模型，数据不出设备
- 连接家里电脑上的 Ollama 或 LM Studio 进行局域网推理
- 自带 API key 通过 OpenRouter 等云服务聊天
- 通过 MCP 让模型调用文件、Web API、shell 等工具

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: LocalMind is an open-source Android and iOS chat app for LLMs. Run GGUF and LiteRT models fully offline on your phon
> L33: |On-device|Offline|GGUF (llama.cpp via `llamadart`) and LiteRT (`flutter_edge_ai`) models|
> L43: - **On-Device AI Support (iOS & Android)**: Private, fast, and offline. Run powerful GGUF and LiteRT models (Gemma,

## 星数曲线

```mermaid
xychart-beta
    title "abdulmominsakib/localmind 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 282 --> 363
    line [295, 296, 288, 311, 316, 319, 321, 326, 329, 330, 333, 334, 338, 340, 341, 343, 348, 349, 350, 353, 357, 357]
```

2026-11-01 295 → 2026-12-04 357（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6dfa4be0e762` · [字段定义](../../DATASET.md)*
