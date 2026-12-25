# sthunaivi-ai/thunaivi-voice-ai

⭐ 10 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/sthunaivi-ai/thunaivi-voice-ai) · [官网](https://thunaivi.io/voice-ai/) · 个人维护

**给中小商家用的自托管泰米尔语 AI 电话接线员**

以泰米尔语为主的自托管语音代理：接入 Asterisk 电话系统，用 Whisper 做泰米尔语音识别、Ollama LLM 加工具做对话决策、Piper 做泰米尔语音合成、Pipecat 编排。提供进线应答、预约（读回确认后才保存）、留言、按键 IVR、转人工、外呼提醒与营销活动、拖拽式呼叫流程构建器和多租户 Web 仪表盘，一台服务器可服务多个商家。需带公网 IP 的 Linux 服务器，约 24 核 / 24 GB 内存即可试运行，无需 GPU 与付费 AI API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 泰米尔语优先的对话式电话应答、预约、留言与转人工
- 外呼活动与付款提醒（EMI/租金/费用），答案逐条存档
- 拖拽式 call flow builder 与多租户仪表盘
- 全开源组件栈（Whisper/Ollama/Piper/Pipecat/Asterisk），无付费 AI API

## 适用场景

- 诊所/美容/维修店让 AI 24 小时接听预约电话
- 对客户批量外呼做 appointment 确认与付款提醒
- 学校/商家用 AI 回答营业时间、收费等常见问题
- 多商家共用一台服务器、各自独立数据与登录

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: **thunaivi** (துணைவி, "helper") is an AI voice agent that **answers your business phone in
> L91:   or SIP        system)     think  (Ollama LLM + tools) ──► PostgreSQL ◄── Dashboard (owners, admin)
> L95: Everything is open source and runs on your own server. No paid AI APIs.

## 星数曲线

```mermaid
xychart-beta
    title "sthunaivi-ai/thunaivi-voice-ai 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-13", "2026-12-17", "2026-12-25"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-12-07 8 → 2026-12-25 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1421928ac281` · [字段定义](../../DATASET.md)*
