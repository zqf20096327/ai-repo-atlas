# LiveHelperChat/livehelperchat

⭐ 2,264 · PHP · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/LiveHelperChat/livehelperchat) · [官网](http://livehelperchat.com) · 个人维护

**给网站接入在线客服的开源应用，含机器人与音视频**

自托管的开源在线客服系统，提供 Web 与移动端应用，支持语音、视频与屏幕共享，可接入 Telegram、Twilio（WhatsApp）、Facebook Messenger 等渠道。机器人模块允许接入任意第三方 AI（文档中给出 Rasa、ChatGPT、Ollama、Gemini、Dialogflow 等集成示例），另有基于 DeepPavlov 的侮辱检测与情感分析。安装方式包括 git clone 后 composer install（需 PHP ≥8.2）或直接下载 release，另有 Docker 支持。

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

- 多渠道客服接入：Telegram、Twilio/WhatsApp、Facebook Messenger、Viber、Discord 等
- 机器人可接入任意第三方 AI，文档含 ChatGPT/Ollama/Gemini/Rasa/Dialogflow 集成说明
- Agora 或 Jitsi 提供语音、视频与屏幕共享
- ElasticSearch + NodeJS + PHP-Resque 支撑大规模聊天负载

## 适用场景

- 给公司网站添加免费的在线客服窗口
- 把客服机器人接到自建或第三方 AI 模型上自动回复
- 通过 Telegram/WhatsApp/Messenger 统一管理多渠道客户消息

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: It's an open-source powered application that brings simplicity and usability into one place. With Live Helper Chat, 
> L54:  * Bot with the possibility to integrate any third-party AI
> L73:  * Insult detection powered by DeepPavlov.ai and NudeNet

## 星数曲线

```mermaid
xychart-beta
    title "LiveHelperChat/livehelperchat 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2257 --> 2265
    line [2258, 2259, 2258, 2259, 2260, 2261, 2262, 2261, 2262, 2261, 2262, 2263, 2264, 2264]
```

2026-11-30 2,258 → 2026-12-29 2,264（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `268ffc436154` · [字段定义](../../DATASET.md)*
