# openai/openai-realtime-twilio-demo

⭐ 539 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/openai/openai-realtime-twilio-demo) · 组织维护

**用 OpenAI Realtime API + Twilio 搭建电话语音 AI 助手的示例工程**

官方示例仓库，演示将 OpenAI Realtime API 与 Twilio 电话呼叫结合，构建可接打电话的 AI 语音助手。包含两部分：NextJS 前端 webapp 用于通话配置与转录展示；Express websocket-server 接收 Twilio 双向音频流并转发至 Realtime API。通过 TwiML webhook 与 ngrok 隧道打通呼叫链路，含 function calling 的 mock 示例。README 明确说明该项目未做完善打磨，安全实践存在不足，仅作参考使用，部署前需自行进行安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- webapp（NextJS）+ websocket-server（Express）双端架构
- Twilio 双向音频流与 Realtime API 间转发消息
- 含 function calling 的 mock 演示
- 提供 ngrok 隧道配置与 webhook 全流程说明

## 适用场景

- 搭建接听电话的 AI 语音助手原型
- 学习 Realtime API 与 Twilio 音频流的对接方式
- 参考实现通话转录的前端展示

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Combine OpenAI's Realtime API and Twilio's phone calling capability to build an AI calling assistant.
> L21: This repo implements a phone calling assistant with the Realtime API and Twilio, and had two main parts: the `webap

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-twilio-demo 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 538 --> 540
    line [539, 539]
```

2026-12-21 539 → 2026-12-26 539（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d324675a7c00` · [字段定义](../../DATASET.md)*
