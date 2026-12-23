# pipecat-ai/pipecat

⭐ 18,094 · Python · BSD-2-Clause · 推送 2026-12-22 · [GitHub](https://github.com/pipecat-ai/pipecat) · [官网](https://pipecat.ai) · 组织维护

**Python 实时语音与多模态 AI Agent 开发框架**

pipecat 是一个用于构建实时语音与多模态对话 Agent 的开源 Python 框架：以可组合管线编排语音识别、文本转语音、LLM 调用、传输层（WebSocket/WebRTC）与会话逻辑，支持单 Agent 或跨进程/跨机器的多 Agent 协作（handoff、并行分发、共享总线）。默认只装核心框架，按需以 extras 添加第三方 AI 服务；配套 JavaScript/React/Swift/Kotlin 等客户端 SDK、CLI 脚手架与部署工具、Pipecat Flows 结构化对话组件。要求 Python 3.11–3.14。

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

- 可组合管线编排 STT/TTS/LLM/传输层，支持单机与分布式多 Agent
- 语音优先：集成语音识别、TTS 与会话处理，低延迟传输（WebSocket/WebRTC）
- 多平台客户端 SDK（JavaScript/React/Swift/Kotlin/C++/ESP32）
- CLI 脚手架与 Pipecat Cloud 部署，Pipecat Flows 结构化对话

## 适用场景

- 构建电话客服或外呼语音 Agent（对接 Twilio 等）
- 开发流式语音助手与 AI 陪伴类应用
- 搭建语音+视频+图像的多模态交互界面
- 组合多个专职 Agent 的复杂对话系统

## 场景标签

`语音 Agent` `Agent 框架` `多智能体` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Pipecat** is an open-source Python framework for building real-time voice and multimodal conversational agents. Bu
> L24: - **Pluggable**: Supports many AI services and tools
> L87: ## 🧩 Available services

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `88d6e3d30f06` · [字段定义](../../DATASET.md)*
