# microsoft/voice-agent

⭐ 23 · JavaScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/voice-agent) · [官网](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent?pivots=portal) · 组织维护

**给企业开发者的语音 Agent 构建服务社区中心**

微软 Foundry Agent Service 中 Voice Agent 的官方社区仓库，用于汇集问题反馈、资源链接与可运行示例。Voice Live 提供实时语音交互（识别、合成、打断处理），Voice Agent 在其上增加托管 agent、版本化配置、工具与知识接入、会话状态管理、追踪与评测能力。支持 speech-to-speech 与级联（STT→LLM→TTS）两类管线，可通过 Teams 与 Twilio 接入呼入呼出电话，提供 Python/Java/JS/C# SDK 与本地 Portal UI（端口 9527）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 speech-to-speech 与 STT→LLM→TTS 级联两类语音管线
- 提供 Python、Java、JavaScript/TypeScript、C#/.NET 四种 SDK
- 本地 Portal 提供示例模板，无需本地 MCP 进程或 Foundry 连接即可运行
- 可通过 Teams 与 Twilio 连接呼入呼出通话

## 适用场景

- 构建呼叫中心的实时语音对话 agent
- 将企业知识接入带语音与头像的客服 agent
- 通过 Teams 电话接入语音应答服务
- 对语音会话做追踪、监控与评测

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L20: Voice Live is the foundation for real-time voice interaction, and Voice Agent builds on that foundation to deliver 
> L113: ## Voice Agent Extended Samples
> L6: This repository is the official community hub for Voice Agent in Foundry Agent Service. Here you'll find:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/voice-agent 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 10 --> 24
    line [11, 12, 13, 14, 15, 16, 22, 23, 23]
```

2026-11-26 11 → 2026-12-25 23（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0ff53b248bf9` · [字段定义](../../DATASET.md)*
