# Psycho051378/PAi_Android

⭐ 11 · Kotlin · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Psycho051378/PAi_Android) · 个人维护

**Android 原生运行的自主 AI Agent 应用：语音、设备控制与任务自动化**

以 Kotlin 编写的 Android 应用，内置 ReAct 决策循环、工具系统、技能商店、长期记忆与任务调度器，支持接入 DeepSeek、OpenAI、OpenRouter、Ollama 等多个 AI 提供方，并可在本地运行 Gemma/Qwen 模型。Agent 可读写邮件/SMS/联系人、拨打电话、控制智能家居（WiZ/Yeelight/MQTT 等）、执行 Python 技能、通过无障碍服务操作屏幕，并提供审批策略、审计日志与 Android Keystore 加密存储等安全机制。当前处于活跃开发状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ReAct 决策循环 + 智能路由（云端/本地按复杂度分发）
- 本地 RAG 索引文档，BM25 检索无需外部嵌入
- MCP 客户端（Streamable HTTP + OAuth 2.1）
- Vosk 离线语音识别与流式 TTS 唤醒词模式

## 适用场景

- 在手机上通过语音让 Agent 代打电话、发短信、查天气
- 把手机变成智能家居的本地控制中枢
- 后台定时执行自动化任务并按审批策略确认危险操作
- 让 Agent 对文档/网页做多轮深度研究并导出报告

## 场景标签

`语音 Agent` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: **PAi Android** is a full-featured AI agent running natively on Android. Unlike cloud chatbots or simplified wrapper
> L15: - **Multi-provider AI** — DeepSeek, OpenAI, OpenRouter, Ollama, Custom endpoints
> L96: - **Voice control** - offline speech recognition with Vosk plus streaming TTS; choose and preview the TTS voice in 

## 星数曲线

```mermaid
xychart-beta
    title "Psycho051378/PAi_Android 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-26 10 → 2026-12-31 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4568400a7979` · [字段定义](../../DATASET.md)*
