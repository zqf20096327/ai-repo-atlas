# Crokily/pi-durable-bot

⭐ 490 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**在聊天软件里运行个人 AI agent 的开源运行时**

Pots 构建在 pi-durable 之上，是一个部署在用户自己机器上的个人 agent：接入 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道，可订阅登录、40+ 供应商 API key 或本地模型三种方式接入模型。机制上采用 code mode——agent 获得 read/write/bash 等通用工具并自行编写脚本完成任务；用 judge 分类器决定是否响应群消息；支持后台子 agent、崩溃后恢复、跨渠道统一记忆（本地 SQLite 日志）。需要 Node 24+。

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

- code mode：agent 自写 JavaScript 脚本调用工具与 MCP 工具，在沙箱执行
- judge 分类器先行判断群消息是否与 bot 职责相关，降低用量消耗
- 本地 SQLite 消息日志 + 跨渠道单一记忆，崩溃后从断点继续
- 订阅登录（ChatGPT/Claude/Grok/Kimi 等）或 Ollama/llama.cpp 本地模型

## 适用场景

- 在 Telegram/Slack 里给 bot 派活，它只在需要我时发链接找我
- 让 bot 监控商品库存并自行完成安装配置类任务
- 群聊中多个 bot 分工（开发/市场），judge 控制谁被唤醒

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L45:  Already pay for ChatGPT or Claude? It runs on that. Your subscription: ChatGPT, Claude, Google AI Pro, GitHub Copi
> L130: This is **code mode**: the agent gets a few general tools (`read`, `write`, `edit`, `bash`, `grep`, `find`, `scree

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 65 --> 528
    line [103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476, 480, 483, 487, 488, 489, 490, 490]
```

2026-11-28 103 → 2026-12-27 490（+387）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e43724b40c20` · [字段定义](../../DATASET.md)*
