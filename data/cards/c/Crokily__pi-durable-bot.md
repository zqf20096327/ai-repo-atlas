# Crokily/pi-durable-bot

⭐ 455 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**在既有聊天软件里运行的开源个人 Agent 机器人**

pi-durable-bot（Pots）构建于 pi-durable 之上，把个人 AI Agent 接入 Slack、Discord、Telegram、飞书、微信、邮件等渠道，复用用户已有的订阅或 API key 作为模型来源。机制上包括：跨渠道共享的本地 SQLite 消息日志与记忆、三种唤醒方式（被 @、自行判断是否相关、定时巡视）、代码模式（读写文件、shell、屏幕操作）、崩溃后从断点续跑、以及把长任务交给后台子 Agent。MIT 许可，需 Node 24+，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Slack/Discord/Telegram/飞书/微信/邮件等渠道，一个机器人多渠道共享记忆
- 订阅登录（ChatGPT、Claude、Grok 等）、40+ 提供商 API key 或本地模型（Ollama/llama.cpp）任选
- 代码模式：Agent 自行编写并运行脚本，具备 shell、文件与屏幕操作能力
- 本地 SQLite 日志保存全部消息，支持崩溃续跑与后台子 Agent 分工

## 适用场景

- 在手机上通过 Telegram/微信给 Agent 派活，它完成后再通知我
- 让机器人监听群聊，只在涉及自己职责时发言并处理任务
- 在自己的电脑/服务器上运行一个不受单一厂商锁定、数据留在本地的个人助理

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L45:  Already pay for ChatGPT or Claude? It runs on that. Your subscription: ChatGPT, Claude, Google AI Pro, GitHub Copi
> L112: Every message in every place you invite it to lands in one inbox: channel messages that never mention it, edits, d

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 30 --> 466
    line [66, 69, 72, 73, 75, 78, 79, 82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430]
```

2026-11-15 66 → 2026-12-14 430（+364）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f8baa82c725e` · [字段定义](../../DATASET.md)*
