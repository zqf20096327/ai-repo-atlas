# blorpleapp/blorple

⭐ 61 · Dart · MIT · 推送 2026-12-22 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 个人维护

**Android 本地离线 AI 聊天应用，无需账号**

基于 Flutter 的 Android 离线聊天应用与本地 LLM 运行器：支持在设备上通过 llama.cpp 运行 GGUF 模型、LiteRT-LM 运行 .litertlm 包，也可连接 Ollama、LM Studio、vLLM 等 OpenAI 兼容服务器。提供 PDF/文本导入与混合检索、离线 59 语言翻译、语音听写与 Whisper 转录、Stable Diffusion 文生图、MCP 工具接入及本地 OpenAI 兼容 API 服务。聊天与文档留在应用沙箱，无账号、无广告、无分析 SDK。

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

- 设备端运行 GGUF（llama.cpp/llamadart）与 LiteRT-LM 模型
- 本地 PDF/TXT/Markdown/CSV 检索（BM25+向量）并附来源引用
- 工具系统含 MCP 服务器接入与每轮意图检查
- 本地 OpenAI 兼容服务器（/v1/chat/completions 等）

## 适用场景

- 在手机上无网络离线使用本地大模型对话
- 导入本地 PDF 等文档做带引用的知识问答
- 连接自建 Ollama/vLLM 服务器在手机上使用
- 接入远程 MCP 工具服务器扩展聊天能力

## 场景标签

`图像生成` `RAG` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L28: Blorple is a private, local-first offline AI chat app and local LLM runner for
> L3: **Offline AI chat app for Android. Run GGUF (llama.cpp) and LiteRT-LM models on your phone, or connect Ollama, LM St

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 34 --> 63
    line [36, 40, 42, 43, 44, 48, 49, 51, 52, 53, 54, 55, 57, 59, 61, 61]
```

2026-12-03 36 → 2026-12-23 61（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `282e5d58f283` · [字段定义](../../DATASET.md)*
