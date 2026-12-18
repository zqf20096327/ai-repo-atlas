# pipecat-ai/pipecat

⭐ 17,912 · Python · BSD-2-Clause · 推送 2026-12-18 · [GitHub](https://github.com/pipecat-ai/pipecat) · [官网](https://pipecat.ai) · 组织维护

**面向开发者的实时语音与多模态 AI agent 构建框架**

开源 Python 框架，用于构建实时语音与多模态对话 agent，支持单 agent 与多 agent 系统（handoff、并行 fan-out、共享总线、跨进程分布式部署）。编排音频/视频、AI 服务、传输与对话管线；接入语音识别、TTS、LLM 等多类服务，传输层支持 WebRTC/WebSocket。核心框架默认轻量，第三方服务通过 extras 安装。由 Daily 与社区维护，提供多平台客户端 SDK 与 CLI 工具。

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

- 语音优先管线：集成语音识别、TTS 与对话处理
- 多 agent 架构：handoff/并行 fan-out/sidecar/分布式部署
- 支持 WebSocket、WebRTC 等低延迟传输（Daily、LiveKit 等）
- 多平台客户端 SDK：JavaScript/React/Swift/Kotlin/C++/ESP32

## 适用场景

- 构建电话客服与外呼语音 agent
- 搭建语音助手与 AI 陪伴类应用
- 构建语音、视频多模态交互界面
- 设计结构化多步骤对话流程（Pipecat Flows）

## 场景标签

`语音 Agent` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Pipecat** is an open-source Python framework for building real-time voice and multimodal conversational agents. Bu
> L23: - **Voice-first**: Integrates speech recognition, text-to-speech, and conversation handling
> L95: |Transport|Daily (WebRTC), FastAPI Websocket, LiveKit (WebRTC), SmallWebRTCTransport, Vonage (WebRTC), WebSocket Se

## 星数曲线

```mermaid
xychart-beta
    title "pipecat-ai/pipecat 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 17269 --> 17935
    line [17324, 17347, 17363, 17368, 17377, 17401, 17438, 17457, 17484, 17496, 17515, 17542, 17564, 17581, 17606, 17627, 17635, 17652, 17694, 17720, 17744, 17765, 17784, 17819, 17837, 17880]
```

2026-11-19 17,324 → 2026-12-18 17,880（+556）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5014f8feb4c6` · [字段定义](../../DATASET.md)*
