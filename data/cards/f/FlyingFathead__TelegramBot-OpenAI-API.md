# FlyingFathead/TelegramBot-OpenAI-API

⭐ 40 · Python · 推送 2026-11-04 · [GitHub](https://github.com/FlyingFathead/TelegramBot-OpenAI-API) · [官网](https://github.com/FlyingFathead/TelegramBot-OpenAI-API) · 个人维护

**接 OpenAI/Perplexity 的多功能 Python Telegram 机器人**

基于 Python 的 Telegram 机器人，通过 OpenAI API 与 Perplexity API 提供对话与语音转写（可配置 Whisper/gpt-4o-transcribe 等 STT 模型）。附带天气与地理信息（OpenWeatherMap/WeatherAPI/NWS/MapTiler/Openrouteservice）、定时提醒、token 用量统计与限流、每日额度超限后自动在高级与轻量模型间切换、Elasticsearch RAG 与 RSS 触发的搜索、DuckDuckGo 网页检索与页面抓取、计算器函数调用。需 Telegram bot token 与 OpenAI 项目密钥，支持 Linux 直装或 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram 语音消息经 OpenAI speech-to-text 转写，STT 模型可配置
- Perplexity API 模型与 OpenAI 模型并用
- 内置 Elasticsearch RAG 步骤与 Q&A 对生成
- 每日 token 用量追踪、限流与高级/轻量模型自动切换

## 适用场景

- 在 Telegram 群组/私聊中提供 AI 对话与语音转写
- 接入自有文档做 RAG 问答与知识补充
- 通过 bot 查询天气、地图导航与股价
- 需要按用户限额控制 API 成本的部署

## 场景标签

`聊天机器人` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7: - **A simple-to-use, quick-to-deploy Python-based Telegram bot for OpenAI API & Perplexity API**
> L8: - **🎙 Transcribed Telegram voice messages via OpenAI speech-to-text models (Whisper and others)**
> L16: - **📊 Daily token usage tracking & rate limiting for API usage / cost management**

## 星数曲线

```mermaid
xychart-beta
    title "FlyingFathead/TelegramBot-OpenAI-API 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-13 40 → 2026-12-12 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b9789a97d89b` · [字段定义](../../DATASET.md)*
