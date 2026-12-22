# LiveHelperChat/livehelperchat

⭐ 2,261 · PHP · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/LiveHelperChat/livehelperchat) · [官网](http://livehelperchat.com) · 个人维护

**为网站提供开源在线客服，含音视频与机器人集成**

开源的网站在线客服系统：提供访客聊天窗口、坐席工作台、多渠道接入（Telegram/Viber/Discord/Facebook Messenger/WhatsApp/Twilio 短信）、移动与桌面客户端，以及音视频与屏幕共享（Agora/Jitsi）。机器人模块可接入第三方 AI（ChatGPT、Ollama、Gemini、Rasa、Dialogflow 等），并包含 DeepPavlov 情感分析与侮辱检测集成。安装方式为 git clone + composer（PHP ≥8.2）或直接下载 release；README 未见部署硬件要求，高负载场景提及依赖 ElasticSearch 与 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Telegram、Twilio (WhatsApp)、Facebook Messenger 等多渠道接入
- Bot 模块可集成任意第三方 AI（ChatGPT/Ollama/Gemini/Rasa/Dialogflow 等）
- Agora（付费）与 Jitsi（免费）的语音、视频与屏幕共享
- Web、移动端、桌面端（Electron/原生）多端客户端

## 适用场景

- 在网站上搭建免费的自托管在线客服
- 通过机器人接入自己的 AI 服务先处理访客问题
- 统一管理来自多个聊天渠道的客户咨询
- 需要音视频与屏幕共享的远程支持场景

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: It's an open-source powered application that brings simplicity and usability into one place. With Live Helper Chat, 
> L54:  * Bot with the possibility to integrate any third-party AI

## 星数曲线

```mermaid
xychart-beta
    title "LiveHelperChat/livehelperchat 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 2257 --> 2263
    line [2258, 2259, 2258, 2259, 2260, 2261, 2262, 2261, 2262, 2261, 2261]
```

2026-11-23 2,258 → 2026-12-22 2,261（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `60d6719376ea` · [字段定义](../../DATASET.md)*
