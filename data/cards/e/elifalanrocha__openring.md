# elifalanrocha/openring

⭐ 35 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/elifalanrocha/openring) · [官网](https://realvalorai.com.br/openring) · 组织维护

**自托管语音 AI 代理平台，兼容 Vapi API，可 100% 本地免费运行**

OpenRing 以 npm 包形式自托管运行 AI 电话代理与语音代理：通话经 Twilio、Telnyx、Plivo、Vonage 或 SIP 接入，内部由 Pipecat 管线将语音转文本、调用模型并回放语音，仪表盘展示逐轮延迟、转录与各提供商费用。兼容 Vapi 的 assistant JSON 与 webhook，可一键导入 Vapi 账户。无需 Docker 即可 npx 启动；免费本地栈为 Whisper（语音识别）、Ollama（本地模型）与 Kokoro（CPU 语音合成）。电话外呼功能仍处 beta，仅对着模拟 Twilio 测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Vapi 兼容 API：改 base URL 即可迁移，支持一键导入账户
- 免费本地栈：Whisper + Ollama + Kokoro，音频不出本机
- 经 Twilio、Telnyx、Plivo、Vonage 或 SIP 接打电话，含批量外呼活动
- 模型路由预设（Fastest/Cheapest/Reliable/Custom）与备份模型故障切换

## 适用场景

- 替代按分钟收费的托管语音平台，自建 AI 电话客服/接待员
- 用本地 Whisper、Ollama、Kokoro 零费用试跑语音代理
- 把现有 Vapi 助手批量迁移到自己的服务器
- 让 Claude Code、Cursor 等 MCP 客户端发起真实电话完成任务

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **The open-source, self-hosted Vapi alternative for voice AI agents. Vapi-compatible API, no platform fee.**
> L79: Each call runs a Pipecat pipeline: the caller's speech becomes
> L95: |Run it on your server|✅ `npx openring`, no Docker needed (Docker works too)|❌ Their cloud|Their cloud; on-premise 

## 星数曲线

```mermaid
xychart-beta
    title "elifalanrocha/openring 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-25 28 → 2026-12-24 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2bfa052f417f` · [字段定义](../../DATASET.md)*
