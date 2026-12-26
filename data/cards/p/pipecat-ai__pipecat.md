# pipecat-ai/pipecat

⭐ 18,177 · Python · BSD-2-Clause · 推送 2026-12-24 · [GitHub](https://github.com/pipecat-ai/pipecat) · [官网](https://pipecat.ai) · 组织维护

**给开发者构建实时语音与多模态 AI Agent 的 Python 框架**

Pipecat 是一个开源 Python 框架，用于构建实时语音与多模态对话 Agent，支持单 Agent 与多 Agent 系统（handoff、并行 fan-out、共享总线、跨进程/机器分布式部署），编排音频视频、AI 服务、传输层与对话管道。框架以可插拔方式集成语音识别、TTS、LLM、视觉、VAD 等数十类服务，默认仅含核心框架，第三方服务按 extras 安装；提供多平台客户端 SDK（JS/React/Swift/Kotlin/C++/ESP32）、CLI 脚手架、结构化对话组件 Pipecat Flows、调试器 Whisker 及云端部署路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 33,339 位贡献者
- 涨星:近 1 天 **+30**(自 20261016 起算)
- 安装:pypi 包 `pipecat-ai` 月下载 1,043,553
- 平台:ANDROID / IOS · 协议:OLLAMA

## 能力要点

- 可插拔服务架构：STT/LLM/TTS/Speech-to-Speech/VAD 等数十项服务按 extras 选装
- 多 Agent 编排：handoff、并行 fan-out、sidecar、分布式部署
- 官方多平台客户端 SDK（JavaScript/React/Swift/Kotlin/C++/ESP32）
- CLI 脚手架 pipecat init，可在极短时间内生成可运行的 bot

## 适用场景

- 构建电话客服/外呼 Agent（对接 Twilio、Telnyx 等语音通道）
- 开发语音助手与 AI 陪伴类应用
- 搭建需要低延迟实时交互的多模态界面
- 实现带状态管理的结构化多步对话流程（餐厅预订等）

## 场景标签

`语音 Agent` `Agent 框架` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Pipecat** is an open-source Python framework for building real-time voice and multimodal conversational agents. Bu
> L92: |LLMs|Anthropic, AWS, Azure, Baseten, Cerebras, Crusoe, Deepgram, DeepSeek, Fireworks AI, Gemini, Grok, Groq, Incep
> L95: |Transport|Daily (WebRTC), FastAPI Websocket, LiveKit (WebRTC), SmallWebRTCTransport, Vonage (WebRTC), WebSocket Se

## 星数曲线

```mermaid
xychart-beta
    title "pipecat-ai/pipecat 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17385 --> 18249
    line [17457, 17484, 17496, 17515, 17542, 17564, 17581, 17606, 17627, 17635, 17652, 17694, 17720, 17744, 17765, 17784, 17819, 17837, 17880, 17912, 17936, 17947, 18042, 18094, 18123, 18157, 18177]
```

2026-11-27 17,457 → 2026-12-26 18,177（+720）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f7fb6500f73b` · [字段定义](../../DATASET.md)*
