# Crokily/pi-durable-bot

⭐ 330 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护

**自托管的开源 AI 同事机器人：读全渠道消息并自主行动**

基于 pi-durable 与 Chat SDK 构建的自托管 agent 机器人：读取用户接入的频道消息、邮件与日程，通过三类唤醒机制（被 @、judge 分类器判定、定时巡检）自主决定是否行动，在本机用自己的 shell/浏览器/文件完成研究、报表、监控、填表等任务，并将所有消息存入本地 SQLite 日志供 SQL 查询。模型可用订阅登录、40+ 提供商 API、OpenAI 兼容端点或 Ollama 等本地模型。MIT 许可，支持 Slack、Discord、Telegram 与 Teams（预览）。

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

- 三类唤醒机制：@提及、judge 分类器预筛、自主定时巡检
- code mode：read/write/bash/screen 等通用工具，自己写脚本完成任务
- 崩溃后从断点恢复，不重复发送消息
- 本地 SQLite 日志保存全部消息，支持多 bot 各自人设与记忆

## 适用场景

- 在 Slack 里让 bot 自动回答定价类问题并附对比页面
- 让 bot 自己定时检查客户报价并跟进提醒
- 自托管环境下用本地模型处理团队频道事务，数据不出机器

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **The open-source Grok Bot alternative: an AI coworker that acts on its own.**
> L44: **Any model.** Log in once with a subscription you already pay for, use an API key from any of the 40+ providers pi
> L83: It has a real machine with a shell, files, the internet, and a screen it uses like a person: the browser and the ap

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 362
    line [4, 5, 20, 24, 37, 58, 60, 63, 66, 69, 72, 73, 75, 78, 79, 82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330]
```

2026-10-31 4 → 2026-12-05 330（+326）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3165fa065574` · [字段定义](../../DATASET.md)*
