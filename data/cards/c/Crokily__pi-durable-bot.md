# Crokily/pi-durable-bot

⭐ 487 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**在聊天应用中运行个人 AI agent，复用已有订阅**

基于 pi-durable 的开源个人 agent（MIT），部署在用户自己的机器上，接入 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道，可登录已有订阅、使用 API key 或本地模型驱动。核心机制包括：本地 SQLite 消息日志、三种唤醒方式（被 @、主动判断、定时巡逻）、judge 分类器过滤群消息、code mode 让 agent 自己写脚本并使用 shell/浏览器/屏幕，以及 task 工具派生后台子 agent。崩溃后可从断点恢复，跨渠道共享单一记忆。需要 Node 24+。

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

- 一个 bot 同时接入 Slack/Discord/Telegram/飞书/微信/邮件等多渠道，共享一份记忆
- 订阅登录（ChatGPT/Claude/Grok/Kimi 等）、40+ provider API key 或本地模型（Ollama/LM Studio/llama.cpp）三种模型来源
- code mode：agent 用 read/write/bash/screen 等通用工具自写脚本并持久保留
- judge 分类器与本地 SQLite 日志，支持崩溃恢复与后台子 agent

## 适用场景

- 在手机上派任务给 bot，让它主动跑腿只在必要时通知我
- 把群聊里的重复性工作交给带分工的 bot（如开发/市场各一个）
- 用已有 AI 订阅或本地模型自建持久运行的个人助理

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L45:  Already pay for ChatGPT or Claude? It runs on that. Your subscription: ChatGPT, Claude, Google AI Pro, GitHub Copi
> L121: |**It notices**|overhears something that is their job|Every message that does not mention it comes to it too, and 

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 42 --> 527
    line [82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476, 480, 483, 487]
```

2026-11-24 82 → 2026-12-23 487（+405）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5ad54baa9a60` · [字段定义](../../DATASET.md)*
