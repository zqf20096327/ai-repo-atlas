# rishabkumar7/twilio-cr-gemini-python

⭐ 36 · Python · 推送 2026-11-13 · [GitHub](https://github.com/rishabkumar7/twilio-cr-gemini-python) · 个人维护

**开发者：用 Twilio 通话+Gemini 构建电话语音 AI 助手**

基于 FastAPI 的 Python 应用：用户拨打 Twilio 号码后，ConversationRelay 建立 WebSocket 连接，通话语音由 Twilio 转写为文本，发送给 Google Gemini API（gemini-2.5-flash）生成回复，再经 Twilio TTS 转为语音播放。支持 Gemini 函数调用（tools.py 中的本地函数，如店铺营业时间查询）。运行需 Python 3.10+、Twilio 账号与语音号码、Google AI API Key，本地服务需通过 ngrok 暴露公网并配置语音 webhook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Twilio ConversationRelay 经 WebSocket 传递转写文本与回复
- 使用 gemini-2.5-flash 模型生成自然语言回答
- 支持 Gemini 函数调用本地工具（tools.py）
- Twilio TTS 将文本回复转为语音播放

## 适用场景

- 给店铺或业务热线接入电话 AI 问答
- 学习 ConversationRelay 与 Gemini 的集成方式
- 实现支持函数调用的电话语音助手原型

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: This project creates a AI voice assistant that uses Twilio Voice and ConversationRelay, and the Google Gemini API to
> L69: 4. The server sends the transcribed text to the **Google Gemini API** and gets a response.

## 星数曲线

```mermaid
xychart-beta
    title "rishabkumar7/twilio-cr-gemini-python 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-22"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-23 33 → 2026-12-22 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bcbb7b66b1ab` · [字段定义](../../DATASET.md)*
