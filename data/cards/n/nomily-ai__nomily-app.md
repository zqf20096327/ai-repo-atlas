# nomily-ai/nomily-app

⭐ 1,027 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/nomily-ai/nomily-app) · [官网](https://geekis.com) · 组织维护 · 中文 README

**零订阅 BYOK 语音记忆 App：本地转写录音并接入 AI Agent**

面向 iPhone、Apple Watch、Android 与 BLE 录音设备的原生语音记录应用：内置 SenseVoice 端侧离线 ASR，无需账号与后端；可选接入自有 Azure/OpenAI/Anthropic/Gemini/Ollama key 生成纪要、思维导图、待办与问答。仓库附带可选 Docker 自托管服务器（Node 22 + Fastify + Postgres），通过 52 个 MCP 工具把录音记忆暴露给 Claude Desktop、Cursor 等 agent，并提供 HMAC webhook、过期分享链接。许可为源码可用（10 人以下团队免费）。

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

- 端侧 SenseVoice 离线转写，无 API key、无服务器、零费用
- BYOK 接入 OpenAI/Anthropic/Gemini/OpenRouter/Ollama 或任意 OpenAI 兼容端点
- 52 个标准 JSON-RPC MCP 工具连接 Claude Desktop/Cursor/Codex
- 可选 Docker 自托管服务器与 HMAC 签名 webhook

## 适用场景

- 会议录音离线转写并生成纪要与思维导图
- 把语音记录接入 Claude/Cursor 作为 agent 上下文
- 局域网内用 faster-whisper 与 Ollama 本地处理语音
- 管理 BLE 录音笔与 Apple Watch 录音库

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L25: **Nomily AI** is a native, zero-subscription voice second brain for iPhone, Apple Watch, Android, and BLE voice rec
> L103: - **On-Device Offline Transcription**: built-in **SenseVoice** on-device ASR runs offline on your phone at \$0 cos
> L77: - **52 standard JSON-RPC tools** (`gateway-tools.json`): list recordings by day (`list_day`), search transcripts, r

## 星数曲线

```mermaid
xychart-beta
    title "nomily-ai/nomily-app 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1014 --> 1028
    line [1017, 1018, 1019, 1017, 1016, 1015, 1016, 1017, 1019, 1020, 1022, 1023, 1024, 1025, 1026, 1027]
```

2026-12-01 1,017 → 2026-12-31 1,027（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `07bd9262f1d9` · [字段定义](../../DATASET.md)*
