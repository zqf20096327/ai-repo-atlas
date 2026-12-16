# Crokily/pi-durable-bot

⭐ 459 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 组织维护 · 中文 README

**接入聊天应用的本地个人 agent，用已有订阅驱动**

基于 pi-durable 构建的开源个人 agent（Pots），运行在用户自己的机器上，接入 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道，用已有的 ChatGPT、Claude、Grok 等订阅登录或 API key/本地模型驱动。机制包括：本地 SQLite 消息日志供 SQL 查询、judge 分类器决定是否响应、code mode 在沙箱写并运行脚本、task 工具派生后台子 agent、崩溃后断点续跑。跨渠道保持单一记忆；MIT 许可，需 Node 24+。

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
- 模型层：订阅登录、40+ 提供商 API key、OpenAI 兼容端点或 Ollama/llama.cpp 本地模型
- judge 分类器过滤群聊消息，仅在职责相关时唤醒
- code mode 提供通用工具并在沙箱中自写脚本完成任务

## 适用场景

- 在手机聊天应用里给 agent 派任务，重要节点才被通知
- 在群聊中作为协作者监听并响应职责范围内的消息
- 用本地模型运行 agent，数据不出本机

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L43: Sign in with the subscription you have, or use an API key or a local model. Choose the models.
> L89: **Any model.** Log in once with a subscription you already pay for, use an API key from any of the 40+ providers pi

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 30 --> 498
    line [69, 72, 73, 75, 78, 79, 82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459]
```

2026-11-17 69 → 2026-12-16 459（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9b42ab6b942c` · [字段定义](../../DATASET.md)*
