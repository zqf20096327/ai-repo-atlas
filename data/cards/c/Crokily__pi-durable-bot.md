# Crokily/pi-durable-bot

⭐ 498 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护

**把个人 AI agent 装进你已在用的聊天应用的机器人**

基于 pi-durable 构建的开源个人 agent 机器人（MIT 许可），运行在用户自己的 macOS/Linux/Windows 机器上，通过 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道收发消息，Telegram/QQ 等部分渠道为预览或规划中。用户用已有订阅（ChatGPT/Claude/Grok/Kimi 等）、40+ 提供商的 API key 或本地模型登录。机制上采用 code mode：agent 获得少量通用工具并自行编写脚本执行；支持跨渠道统一记忆、崩溃后恢复、后台子任务、以及按职责判断是否响应的 judge 分类器。需 Node 24+，可用 Claude Code/Codex/Cursor 辅助安装。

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

- code mode：agent 用 read/write/bash/screen 等通用工具自写脚本完成任务
- 多渠道适配器架构：新平台只需一个 adapter，跨渠道共享一份记忆
- 本地 SQLite 消息日志，可用 SQL 读取全部上下文
- 崩溃恢复、后台 worker、judge 分类器控制唤醒

## 适用场景

- 在手机聊天应用里派活给 agent，让它在你的电脑上执行并汇报
- 在 Slack 群里当同事，只在相关消息出现时响应
- 定时巡检网页价格、跟进事项等例行任务

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L89: **Any model.** Log in once with a subscription you already pay for, use an API key from any of the 40+ providers pi
> L130: This is **code mode**: the agent gets a few general tools (`read`, `write`, `edit`, `bash`, `grep`, `find`, `scree

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 67 --> 537
    line [106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476, 480, 483, 487, 488, 489, 490, 491, 498]
```

2026-12-01 106 → 2026-12-31 498（+392）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2735469ffa85` · [字段定义](../../DATASET.md)*
