# Crokily/pi-durable-bot

⭐ 490 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**跑在聊天软件里的开源个人 agent，用你已有的 AI 订阅**

Pots 是构建在 pi-durable 之上的个人 agent：接入 Slack、Discord、Telegram、飞书/Lark、微信等聊天渠道，使用用户已有的订阅登录（ChatGPT/Claude 等）、API key 或本地模型驱动。以 code mode 运行：自写脚本操作 shell、文件、浏览器与屏幕；具备跨崩溃恢复、后台子任务、SQLite 消息日志、judge 分类器节制唤醒等机制。经 npm 安装，需 Node 24+，支持 macOS/Linux/Windows。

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

- 接入 Slack/Discord/Telegram/飞书/微信等多渠道，一处记忆全渠道共享
- code mode：agent 自写并运行 JavaScript 脚本，调用 shell/文件/MCP 工具
- judge 分类器+被动旁听+定时例行任务三种唤醒机制
- 崩溃恢复、后台子任务、消息不重复发送等持久化机制

## 适用场景

- 在群聊里放一个只在该说话时说话的机器人同事
- 手机发消息布置任务，让它自主完成并只在必要时通知我
- 用已有 ChatGPT/Claude 订阅或本地模型驱动自己的私人 agent
- 让它定时盯价格、跟进事项、监控网页或填表单

## 场景标签

`AI 助手` `聊天机器人` `浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The open-source Grok Bot, without the app.**
> L89: **Any model.** Log in once with a subscription you already pay for, use an API key from any of the 40+ providers pi
> L128: It has a real machine with a shell, files, the internet, and a screen it uses like a person: the browser and the a

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 59 --> 529
    line [98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476, 480, 483, 487, 488, 489, 490]
```

2026-11-27 98 → 2026-12-26 490（+392）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0848a5a3258b` · [字段定义](../../DATASET.md)*
