# elevenlabs/elevenlabs-js

⭐ 458 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/elevenlabs/elevenlabs-js) · [官网](https://elevenlabs.io) · 组织维护

**面向 Node.js 开发者的 ElevenLabs 官方 SDK：语音合成与语音 Agent 接入**

ElevenLabs API 的官方 Node.js 库，提供 TTS 模型调用（Eleven v4、Multilingual v2、Flash v2.5）、流式音频输出、实时语音转文字（含断线恢复的会话续传）等功能；另含 Speech Engine WebSocket 服务器（可挂载到 Express/Next.js 或独立运行）、以链式代码定义 Agent 工作流/工具/Agent 并推送至 API 的能力。安装通过 npm/yarn，播放音频需 MPV 与 ffmpeg。依赖 ElevenLabs 服务与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 TTS、流式音频与实时语音转文字（含会话断线恢复）
- Speech Engine：WebSocket 服务器接入自定义 LLM 提供语音 Agent
- 以链式代码定义 Agent 工作流、工具与 Agent 并推送到 API
- 支持 90+ 语言的语音合成模型调用

## 适用场景

- 在 Node.js 应用中集成 ElevenLabs 文字转语音
- 为聊天 Agent 添加语音交互能力
- 构建实时语音转文字会话并处理断线重连
- 以代码方式管理对话 Agent 的工作流与工具配置

## 场景标签

`语音 Agent` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L12: The official Node SDK for ElevenLabs. ElevenLabs brings the most compelling, rich and lifelike voices to creators a
> L129: Speech Engine lets you build voice-powered AI agents with a custom LLM or add voice to your existing chat agent. T
> L21: npm install @elevenlabs/elevenlabs-js

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/elevenlabs-js 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-18", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 455 --> 459
    line [456, 457, 456, 457, 458, 458]
```

2026-12-02 456 → 2026-12-31 458（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `859c8804ccd1` · [字段定义](../../DATASET.md)*
