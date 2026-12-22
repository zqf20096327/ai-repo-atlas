# codewithmuh/ai-voice-agent

⭐ 26 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/codewithmuh/ai-voice-agent) · [官网](https://codewithmuh.com/agents/voice-receptionist) · 个人维护

**企业级 AI 电话接待员：自动接听来电并预约日程**

基于 Django 5.0 的 AI 电话接待系统：Vapi 承担语音传输层（实时 STT/TTS），后端作为决策中枢驱动 Claude function calling 完成工具执行。接听 24/7 来电后实时查询 Google Calendar 可用时段、锁定预约并生成日历事件，经 Twilio 发送短信确认，通话记录、时长、摘要与来电人数据持久化到 PostgreSQL，并提供 Django Admin 后台管理通话与预约。需配置 Anthropic、Vapi、Twilio、Google 服务账号的 API 凭据，通过 ngrok 暴露回调地址与 Vapi 关联。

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

- Vapi 语音传输 + Django 后端驱动 Claude function calling 的架构
- Google Calendar 实时可用性查询与自动事件创建
- Twilio 短信确认与提醒、通话转录/摘要/情感入库
- Docker Compose 多容器编排与 Django Admin 管理后台

## 适用场景

- 为诊所/门店部署 24/7 自动电话预约接待
- 接听来电并自动写入 Google Calendar 预约
- 对通话记录与来电人信息进行后台审计管理

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: An enterprise AI-powered phone receptionist that answers calls 24/7, checks real-time availability, books appointmen
> L31: Vapi is leveraged as the voice transport layer (Speech-to-Text and Text-to-Speech), while the Django backend acts a
> L45: |**LLM & Reasoning**|Claude API (Anthropic)|Context understanding, conversation flow, agentic tool execution|

## 星数曲线

```mermaid
xychart-beta
    title "codewithmuh/ai-voice-agent 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-23 26 → 2026-12-22 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6f70464dba17` · [字段定义](../../DATASET.md)*
