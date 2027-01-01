# kj-huang/line-english-teacher

⭐ 20 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kj-huang/line-english-teacher) · 个人维护

**LINE 聊天机器人：语音练习英语口语并获纠错反馈**

基于 Node.js 的 LINE 聊天机器人，用户发送语音消息后依次调用 OpenAI Whisper 转录、聊天模型纠正改写句子，回复原文、改进文本及改进句子的语音版。要求 Node.js 22+、ffmpeg、LINE Messaging API 凭据、OpenAI API key 与公网 HTTPS 地址；支持 .env 配置每日请求上限、录音时长/大小、模型选择等，默认每日每用户限 1 条语音。可 npm 本地运行或 docker-compose 部署，含测试、lint、SSH 部署工作流与 webhook 签名校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音消息三步处理：Whisper 转录→模型纠错→回传原文、改进文本与语音版
- 每日请求限额、录音时长与大小上限、音频 TTL 等可配置
- webhook 签名校验、非特权用户只读容器运行等安全措施
- 支持 npm 本地运行与 docker-compose 部署

## 适用场景

- 在 LINE 上随时发语音练英语并获得纠错
- 自托管一个口语陪练机器人给个人或小群使用
- 部署到 AWS 等主机长期运行

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A LINE chatbot that helps you practise spoken English. Send it a voice message and it will:
> L5: 1. transcribe what you said (OpenAI Whisper),
> L6: 2. correct and improve the sentence (OpenAI chat model),

## 星数曲线

```mermaid
xychart-beta
    title "kj-huang/line-english-teacher 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-30 20 → 2027-01-01 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c517f0c26ce1` · [字段定义](../../DATASET.md)*
