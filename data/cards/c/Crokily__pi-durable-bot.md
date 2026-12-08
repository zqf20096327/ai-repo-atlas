# Crokily/pi-durable-bot

⭐ 340 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**在自己账号与聊天应用里运行的持久个人 AI agent 机器人**

基于 pi-durable 构建的开源机器人（MIT），把个人 AI agent 接入用户已有的聊天应用：Slack、Discord、Telegram、飞书/Lark、微信，Teams 与 WhatsApp 为预览。用户以已有订阅登录（ChatGPT、Claude、Grok、Kimi 等）、40+ 提供商 API key 或本地模型运行；agent 在自己的机器上以 code mode 编写并执行脚本完成任务，带单一收件箱（本地 SQLite 日志）、自主唤醒判断、用量耗尽自动恢复、子 agent 协作与网页化输出页面。依赖 Node 24+。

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

- 接入 Slack/Discord/Telegram/飞书/微信等 5+ 聊天平台，多 bot 共享一份记忆
- 订阅登录、40+ 提供商 API key、OpenAI 兼容端点或本地模型（Ollama/LM Studio/llama.cpp）多路径接入
- code mode：agent 用 read/write/bash 等通用工具自写脚本完成任务
- 本地 SQLite 消息日志 + 三种唤醒方式 + 子 agent 后台分工

## 适用场景

- 在手机聊天里派活，让 bot 在自己电脑上跑腿并回报结果
- 让 bot 盯群聊，判断哪些消息与自己职责相关再回应
- 在自建服务器上运行不依赖厂商云端的个人 agent

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: The full personal agent, right inside the chat apps you already use,
> L42:  Already pay for ChatGPT or Claude? It runs on that. Your subscription: ChatGPT, Claude, Google AI Pro, GitHub Copi
> L97: |**How it works**|Calls the tools someone wired in|Writes and runs its own code on its own computer|

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 372
    line [20, 24, 37, 58, 60, 63, 66, 69, 72, 73, 75, 78, 79, 82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 340]
```

2026-11-08 20 → 2026-12-08 340（+320）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `580abe0809d9` · [字段定义](../../DATASET.md)*
