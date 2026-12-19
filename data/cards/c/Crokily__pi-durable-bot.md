# Crokily/pi-durable-bot

⭐ 472 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**接入聊天应用的开源个人 Agent：复用已有 AI 订阅跑任务**

Pots 是运行在用户自己机器上的开源个人代理，接入 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道，可订阅登录（ChatGPT、Claude、Grok 等）、40+ 提供商 API key、OpenAI 兼容端点或本地模型。具备持久记忆（本地 SQLite 日志）、崩溃后恢复、后台子代理、自主唤醒与例行任务机制；遇到验证码等步骤通过链接交给用户操作。依赖 Node 24+，npm 分发，MIT 许可。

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

- 多渠道接入：Slack/Discord/Telegram/飞书/微信/邮件，Teams 与 WhatsApp 为预览
- 订阅登录（ChatGPT/Claude/Grok 等）、40+ 提供商 API 或 Ollama/LM Studio/llama.cpp 本地模型
- 跨渠道单一记忆，本地 SQLite 日志可用 SQL 查询
- code mode：agent 用基础工具自行编写脚本完成任务，支持后台子代理

## 适用场景

- 在群聊里 @ 机器人让它修 bug、发版、写周报
- 手机发消息让它查价、比价并完成安装
- 让它定时监控网页或跟进事项，做完才通知我

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **The open-source Grok Bot, without the app.**
> L9: The full personal agent, right inside the chat apps you already use,
> L121: |**It notices**|overhears something that is their job|Every message that does not mention it comes to it too, and 

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 36 --> 511
    line [75, 78, 79, 82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472]
```

2026-11-20 75 → 2026-12-19 472（+397）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1caa1faeb16f` · [字段定义](../../DATASET.md)*
