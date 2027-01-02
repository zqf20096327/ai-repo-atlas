# andreabat/local-voice-agent-cpu

⭐ 5 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/andreabat/local-voice-agent-cpu) · 个人维护

**面向意大利语/多语言用户的纯 CPU 本地全双工语音助手**

基于 neuphonic/neutts-mini-1 构建的本地语音 agent 项目，提供 CLI（voice_chat.py）与 Web UI（voice_web.py）两种形态，全部组件以 ONNX/ggml 在 CPU 上运行，不依赖 GPU、云端 API 与 PyTorch。管线包含可选唤醒词、Silero VAD 打断、Parakeet/TinyASR 流式识别、LiveKit 语义轮次检测、Ollama 或任意 OpenAI 兼容后端的 LLM、NeuTTS/Kokoro 语音合成，并支持内置工具与 MCP 外部服务器调用。安装使用 uv 管理 Python 依赖，需在 Hugging Face 接受 gated 模型许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% CPU 全双工语音管线：VAD、ASR、轮次检测、LLM、TTS 全本地运行
- 支持 TinyASR 逐词流式识别与 NeuTTS 词级时间戳的卡拉OK字幕 Web UI
- 浏览器端 6.5 秒录音即时克隆语音并导出 .mtv
- 内置工具（时间/天气/定时器/笔记/Wikipedia/本地 RAG）+ MCP stdio 服务器接入

## 适用场景

- 在无 GPU 的笔记本上跑一个本地意大利语语音助手
- 通过语音对本地文档（如 Obsidian 笔记）做检索问答
- 用手机经 LAN HTTPS 扫码直接使用语音模式
- 录制并克隆自定义音色用于 TTS

## 场景标签

`语音 Agent` `语音合成` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: A local project built around `neuphonic/neutts-mini-1` (HN thread: item 51096134) that implements a **100% CPU local
> L24: - **LLM**: Local Ollama in parallel streaming (`think: false`, `keep_alive: 15m`, default `qwen3:8b`, fast alternat
> L126: A local web app (`FastAPI` + full-duplex audio WebSocket) featuring:

## 星数曲线

```mermaid
xychart-beta
    title "andreabat/local-voice-agent-cpu 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-31 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `197f369829d9` · [字段定义](../../DATASET.md)*
