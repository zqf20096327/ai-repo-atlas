# ictinnovations/asterisk-ai-voice-agent

⭐ 37 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ictinnovations/asterisk-ai-voice-agent) · [官网](https://ictinnovations.com/asterisk-ai-voice-agent-audiosocket-open-source/) · 组织维护

**给 Asterisk PBX 用户提供自托管电话 AI 语音对话代理**

作为 Asterisk 的 sidecar 运行：通过 AudioSocket 承接通话音频，执行流式 STT → LLM → TTS 循环，支持打断（barge-in）和工具调用（webhook 形式）。STT 支持 Whisper、ElevenLabs Scribe、60db；LLM 使用 Anthropic Claude 流式输出，可按模块接口替换；TTS 支持本地 Piper（免密钥）或 ElevenLabs。以 Docker、pip 安装或 systemd 服务运行，需要 Asterisk 18+ 及所选服务商的 API 密钥。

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

- AudioSocket 流式 STT → LLM → TTS 通话循环
- caller 打断时立即停止播报（barge-in）
- LLM tool_use 通过用户自控的 webhook 触发外呼/回拨/CRM 操作
- Persona 以 YAML 定义问候语、提示词、语音、模型与工具

## 适用场景

- 在自托管 PBX 上为来电提供语音对话应答
- 让 AI 代理在通话中查询 CRM 或执行转接、回拨
- 对通话延迟、打断与音频节奏进行自建部署调优

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: Put an AI agent on the phone. Asterisk bridges a live call to this sidecar over AudioSocket, and the sidecar runs a 
> L23: - **The brain** is Anthropic Claude, streamed token-by-token so the agent starts replying before the whole answer i

## 星数曲线

```mermaid
xychart-beta
    title "ictinnovations/asterisk-ai-voice-agent 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 31 --> 38
    line [32, 33, 34, 35, 36, 37, 37]
```

2026-12-04 32 → 2027-01-02 37（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `44fa7fb8934c` · [字段定义](../../DATASET.md)*
