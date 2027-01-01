# ictinnovations/asterisk-ai-voice-agent

⭐ 37 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ictinnovations/asterisk-ai-voice-agent) · [官网](https://ictinnovations.com/asterisk-ai-voice-agent-audiosocket-open-source/) · 组织维护

**自托管 AI 电话语音代理：在 Asterisk 通话中接入 STT→LLM→TTS**

一个与 Asterisk PBX 配合的 sidecar 服务：通过 AudioSocket（或可选 chan_websocket）接收通话音频，运行流式语音识别→LLM→语音合成循环，支持打断（barge-in）、工具调用与通话转接/回调等 webhook 逻辑。LLM 为 Anthropic Claude（可按模块接口换用其他模型），TTS 默认本地 Piper（无需 API key），STT 支持 OpenAI Whisper、ElevenLabs Scribe、60db。按 persona（YAML）配置问候语、提示词、声音与工具；以 Docker 或 pip 安装，需 Asterisk 18+ 与所选服务商 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 STT→LLM→TTS 循环，LLM 逐 token 输出以降低响应等待
- 支持打断与 WebRTC VAD 端点检测
- 工具调用通过自控 webhook 执行（转接、回调、CRM 查询）
- Piper 本地 TTS 无需 key；persona 用 YAML 定义

## 适用场景

- 给公司电话热线接入 AI 坐席进行真实对话
- 让 AI 在通话中执行转接、预约回拨、查 CRM
- 在自托管 PBX 上用本地 TTS 跑语音代理，不经过按分钟计费的 SaaS

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Put an AI agent on the phone. Asterisk bridges a live call to this sidecar over AudioSocket, and the sidecar runs a 
> L21: - **The brain** is Anthropic Claude, streamed token-by-token so the agent starts replying before the whole answer i
> L35: 3. It speaks the greeting (TTS → AUDIO frames), then loops: caller audio → STT → on a final transcript, stream the 

## 星数曲线

```mermaid
xychart-beta
    title "ictinnovations/asterisk-ai-voice-agent 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-15", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 30 --> 38
    line [31, 32, 33, 34, 35, 36, 37, 37]
```

2026-12-03 31 → 2027-01-01 37（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1c8f837203f8` · [字段定义](../../DATASET.md)*
