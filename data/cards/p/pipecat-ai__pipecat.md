# pipecat-ai/pipecat

⭐ 18,094 · Python · BSD-2-Clause · 推送 2026-12-22 · [GitHub](https://github.com/pipecat-ai/pipecat) · [官网](https://pipecat.ai) · 组织维护

**实时语音与多模态 AI 代理的开源 Python 构建框架**

pipecat 是一个用于构建实时语音和多模态对话代理的 Python 框架，支持单代理或多代理系统（handoff、并行 fan-out、共享总线、跨进程分布式部署）。框架按管道组织语音识别、TTS、LLM、传输（WebRTC/WebSocket）等组件；维护方 Daily 提供多平台客户端 SDK（JS/React/Swift/Kotlin/C++/ESP32）、CLI 脚手架与 Pipecat Cloud 部署，并通过 extras 按需安装第三方服务依赖。运行要求 Python 3.11–3.14。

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

- 语音/视频管道编排：STT、LLM、TTS、传输组件可组合
- 多代理系统：handoff、并行 fan-out、sidecar、分布式部署
- 内置 Pipecat Flows 结构化对话与多平台客户端 SDK
- CLI 脚手架项目并支持部署到 Pipecat Cloud

## 适用场景

- 构建电话客服/外呼语音机器人
- 开发带语音与视频的多模态对话助手
- 搭建多代理协作的复杂对话系统

## 场景标签

`语音 Agent` `多模态` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Pipecat** is an open-source Python framework for building real-time voice and multimodal conversational agents. Bu
> L24: - **Pluggable**: Supports many AI services and tools
> L92: |LLMs|Anthropic, AWS, Azure, Baseten, Cerebras, Crusoe, Deepgram, DeepSeek, Fireworks AI, Gemini, Grok, Groq, Incep

## 星数曲线

```mermaid
xychart-beta
    title "pipecat-ai/pipecat 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 17306 --> 18165
    line [17377, 17401, 17438, 17457, 17484, 17496, 17515, 17542, 17564, 17581, 17606, 17627, 17635, 17652, 17694, 17720, 17744, 17765, 17784, 17819, 17837, 17880, 17912, 17936, 17947, 18042, 18094]
```

2026-11-24 17,377 → 2026-12-23 18,094（+717）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `17b3ca490a51` · [字段定义](../../DATASET.md)*
