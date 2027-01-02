# openai/openai-realtime-twilio-demo

⭐ 539 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/openai/openai-realtime-twilio-demo) · 组织维护

**用 OpenAI Realtime API 与 Twilio 构建语音通话助手**

官方示例项目，演示将 Twilio 电话呼入经 WebSocket 桥接到 gpt-realtime-2.1 实时语音模型：双向转发 8 kHz G.711 μ-law 音频，服务端语音活动检测驱动打断与转录（gpt-transcribe），支持函数调用（含 get_weather_from_coordo 后端工具）。含两个 npm 包：websocket-server 桥接器与 Next.js webapp 配置/转录面板。提供无需 API key 的离线模拟器与 Playwright CI 测试；真实通话需 Twilio 账号、ngrok 隧道与付费服务。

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

- Twilio 音频流与 Realtime WebSocket 的双向桥接（G.711 μ-law，8 kHz）
- 服务端 VAD 打断与 gpt-transcribe 实时转录
- 离线模拟器：无电话/账号/麦克风/API key 即可验证事件处理
- 函数调用支持自动后端工具与手动面板回复

## 适用场景

- 搭建接听电话并语音对话的 AI 助手原型
- 在本地离线环境验证实时语音事件处理逻辑
- 学习 Twilio Media Streams 与 OpenAI Realtime API 的对接方式

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Combine OpenAI's Realtime API and Twilio's phone calling capability to build an AI calling assistant.
> L51: The demo connects Twilio to `gpt-realtime-2.1` over a Realtime WebSocket. It forwards 8 kHz mono G.711 μ-law audio 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-twilio-demo 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 538 --> 541
    line [539, 540, 539, 539]
```

2026-12-21 539 → 2027-01-02 539（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ff99b194ce61` · [字段定义](../../DATASET.md)*
