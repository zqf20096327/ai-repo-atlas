# openai/openai-realtime-twilio-demo

⭐ 539 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/openai/openai-realtime-twilio-demo) · 组织维护

**把 OpenAI 实时语音 API 接入 Twilio 电话的示例应用**

OpenAI 官方提供的快速入门示例，展示如何将 Twilio 电话通话桥接到 Realtime API：Twilio 通过 TwiML webhook 发起双向音频流，Express 后端在通话与 gpt-realtime-2.1 的 Realtime WebSocket 之间转发 8 kHz G.711 μ-law 音频，Next.js 前端提供通话配置与转录面板。支持服务器端语音活动检测与打断、函数调用工具、离线模拟器（无需电话/账号/密钥）与 Playwright CI 测试。限制：单通话单操作员，实时通话需 ngrok 隧道与付费服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Twilio↔Realtime API 双向 G.711 μ-law 音频桥接
- 服务器端语音活动检测与打断播放
- 函数调用工具（含天气工具与面板手动回复）
- 离线模拟器无需电话、账号、麦克风或 API key

## 适用场景

- 构建接听电话的 AI 语音助手原型
- 本地离线验证实时音频桥接与事件处理逻辑
- 学习 Twilio 双向媒体流与 Realtime WebSocket 的对接方式

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Combine OpenAI's Realtime API and Twilio's phone calling capability to build an AI calling assistant.
> L45: The demo connects Twilio to `gpt-realtime-2.1` over a Realtime WebSocket. It forwards 8 kHz mono G.711 μ-law audio 
> L49: 1. `webapp`: NextJS app to serve as a frontend for call configuration and transcripts

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-twilio-demo 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 538 --> 541
    line [539, 540, 539]
```

2026-12-21 539 → 2027-01-01 539（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7556f5c108d0` · [字段定义](../../DATASET.md)*
