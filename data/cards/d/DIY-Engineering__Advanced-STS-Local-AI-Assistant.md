# DIY-Engineering/Advanced-STS-Local-AI-Assistant

⭐ 16 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/DIY-Engineering/Advanced-STS-Local-AI-Assistant) · [官网](https://www.youtube.com/@DIY_Engineering/featured) · 个人维护

**全本地语音对话 AI 桌面助手：STT+LLM+TTS+RAG**

运行于 Windows 本机的隐私优先语音助手，整合 Faster-Whisper（含 Silero VAD）语音识别、经 LM Studio 接入本地 LLM、Coqui XTTS-V2 语音合成、MiniLM-L6-v2+ChromaDB 的 RAG 长期记忆与文档检索（.pdf/.txt），并提供 MCP 插件服务器扩展 Web 搜索（Tavily）、Windows CLI、Home Assistant、Telegram、Signal 等能力。面向希望在本地运行完整语音对话助手的个人用户。安装依赖 Setup.py 脚本，需 Python 3.12.6、LM Studio 与 NVIDIA GPU 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Faster-Whisper + Silero VAD 低延迟语音识别
- 经 LM Studio 本地服务器运行任意本地 LLM
- MiniLM-L6-v2 + ChromaDB 语义长期记忆与文档检索
- MCP 插件系统扩展 Web 搜索、Home Assistant、Telegram 等

## 适用场景

- 在本地搭建不联网的语音对话助手
- 给本地 LLM 挂载文档 RAG 与长期记忆
- 通过插件让助手控制 Home Assistant 或收发 Telegram/Signal 消息

## 场景标签

`语音 Agent` `AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: A fully local, privacy first AI assistant that runs entirely on your machine, no cloud, no subscriptions, no data le
> L12: - 🎙️ STT - Faster Whisper with Silero VAD for accurate, low-latency voice detection/transcription
> L17: - 🧠 RAG Database - MiniLM-L6-v2 + ChromaDB for Semantic very-long-term memory and document retrieval: ```.pdf .txt`

## 星数曲线

```mermaid
xychart-beta
    title "DIY-Engineering/Advanced-STS-Local-AI-Assistant 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `de3e5ff8931e` · [字段定义](../../DATASET.md)*
