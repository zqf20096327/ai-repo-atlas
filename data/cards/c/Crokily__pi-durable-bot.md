# Crokily/pi-durable-bot

⭐ 489 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**跑在聊天应用里的开源个人 Agent，用已有 AI 订阅驱动**

基于 pi-durable 构建的开源个人 Agent（Pots），接入 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道，以用户已有的订阅登录、API key 或本地模型驱动，可在用户自己的机器上持续运行任务：主动监听群消息并自行判断是否回应、写并运行自己的脚本操作浏览器与应用、崩溃后从断点恢复、长任务交给后台子 Agent，并在需要人工步骤时发送链接交给用户。需要 Node 24+，支持 macOS、Linux、Windows。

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

- 多渠道接入：Slack、Discord、Telegram、飞书/Lark、微信、邮件，Teams 与 WhatsApp 为预览
- 模型接入：订阅登录（ChatGPT、Claude、Grok、Kimi 等）、40+ 提供商 API key、OpenAI 兼容端点或本地模型（Ollama/LM Studio/llama.cpp）
- code mode：Agent 用少量通用工具自行编写并运行脚本操作浏览器、应用与文件
- 崩溃恢复、跨渠道单一记忆、后台子 Agent 与 judge 唤醒机制

## 适用场景

- 在 Telegram/Slack 里派活给机器人，完成比价、装软件等事务
- 群聊中放置 Agent 同事，按职责只在相关消息出现时响应
- 在自己电脑上运行本地模型的隐私优先个人助理
- 定时巡检网页、监控与表单填写等重复性工作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L45:  Already pay for ChatGPT or Claude? It runs on that. Your subscription: ChatGPT, Claude, Google AI Pro, GitHub Copi
> L130: This is **code mode**: the agent gets a few general tools (`read`, `write`, `edit`, `bash`, `grep`, `find`, `scree

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 55 --> 528
    line [94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476, 480, 483, 487, 488, 489]
```

2026-11-26 94 → 2026-12-25 489（+395）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `07db1897a228` · [字段定义](../../DATASET.md)*
