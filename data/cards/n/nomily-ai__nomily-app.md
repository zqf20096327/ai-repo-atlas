# nomily-ai/nomily-app

⭐ 1,025 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/nomily-ai/nomily-app) · [官网](https://geekis.com) · 组织维护 · 中文 README

**BYOK 的手机端语音第二大脑：录音转写、总结并接入 AI Agent**

面向 iPhone/Apple Watch/Android 与 BLE 录音设备的语音记录应用：内置 SenseVoice 离线转写，或接入用户自备的 Azure/OpenAI/Anthropic/Gemini/Ollama 密钥生成摘要、思维导图、待办与问答。可选 Node+Fastify+Postgres 自托管服务器提供跨设备同步、HTTP 音频流、52 个 MCP 工具与 HMAC webhook，供 Claude Desktop/Cursor 等 agent 读取录音记忆。移动端应用可独立运行、无需服务器与账号；许可为 10 人以下团队免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SenseVoice 端侧离线 ASR，无密钥无服务器可独立使用
- 52 个 MCP 工具（POST /v1/mcp）+ 作用域 API key 将录音记忆接入 agent
- 可选 Docker 自托管服务器（2 vCPU/2GB 规格即可），支持 Caddy+MinIO 或 nginx 两种 compose 栈
- BLE 直连 Vobot V05E 录音与 Apple Watch 录制

## 适用场景

- 会议/通话录音离线转写并生成结构化纪要与思维导图
- 把个人录音库作为上下文供 Claude Desktop/Cursor 查询
- 在内网用 faster-whisper+Ollama 搭建完全本地的转写与摘要链路

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: **Nomily AI** is a native, zero-subscription voice second brain for iPhone, Apple Watch, Android, and BLE voice rec
> L80: - **On-Device Offline Transcription**: built-in **SenseVoice** on-device ASR runs offline on your phone at \$0 cost
> L82: - **BYOK AI Summaries, Mind Maps & Q&A**: connect **OpenAI, Anthropic, Gemini, OpenRouter, Ollama**, or any OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "nomily-ai/nomily-app 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1014 --> 1026
    line [1015, 1017, 1018, 1019, 1017, 1016, 1015, 1016, 1017, 1019, 1020, 1022, 1023, 1024, 1025, 1025]
```

2026-11-27 1,015 → 2026-12-26 1,025（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `3f1063b49970` · [字段定义](../../DATASET.md)*
