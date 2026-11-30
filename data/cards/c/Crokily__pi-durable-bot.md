# Crokily/pi-durable-bot

⭐ 106 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 组织维护

**自托管 AI 同事机器人：读取频道消息并自主行动**

基于 pi-durable 构建的开源 AI 同事（bot），接入 Slack、Discord、Telegram、Microsoft Teams（预览）等渠道。它读取被邀请频道内的全部消息、邮件与事件，存入本地 SQLite 日志；通过三种唤醒方式（被 @、自行判断、定时巡查）决定是否回应与行动，并可在自己的机器上用 shell、浏览器等工具写代码、执行任务，崩溃后可从中断处恢复。模型可任选：订阅登录、40+ providers 的 API key、OpenAI 兼容端点或本地模型（Ollama/LM Studio/llama.cpp）。MIT 许可，npm 安装，需 Node 24+。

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

- 读取未 @ 它的消息并自行判断是否回应，可配置 judge 分类器预筛
- code mode：少量通用工具（read/write/edit/bash/screen 等）+ 自写脚本完成任务
- 本地 SQLite 消息日志与跨频道的长期记忆，任务中断后可恢复
- 支持订阅登录、40+ providers、OpenAI 兼容端点与本地模型，密钥在工具输出中掩码

## 适用场景

- 在 Slack/Discord 里部署一个能自主值守并主动汇报的团队机器人
- 让 bot 定时检查网页价格、跟进事项并自行设置提醒
- 在本地模型下运行一个数据不出机器的私有 AI 同事

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **The open-source Grok Bot alternative: an AI coworker that acts on its own.**
> L44: **Any model.** Log in once with a subscription you already pay for, use an API key from any of the 40+ providers pi
> L67: Every message in every place you invite it to lands in one inbox: channel messages that never mention it, edits, de

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 23 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 0 --> 116
    line [3, 4, 5, 20, 24, 37, 58, 60, 63, 66, 69, 72, 73, 75, 78, 79, 82, 89, 94, 98, 103, 105, 106]
```

2026-10-30 3 → 2026-11-30 106（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9543901eaefc` · [字段定义](../../DATASET.md)*
