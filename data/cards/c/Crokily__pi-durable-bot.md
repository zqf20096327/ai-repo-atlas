# Crokily/pi-durable-bot

⭐ 488 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护

**在聊天应用内运行的本地个人 agent，接你已有的订阅**

基于 pi-durable 的开源个人 agent（MIT），部署在用户自己的机器上，通过 Slack、Discord、Telegram、Feishu/Lark、微信、邮件等渠道收发消息，跨渠道共享一份本地 SQLite 记忆。支持订阅登录（pots login）、40+ 提供商 API key、OpenAI 兼容端点或本地模型。采用 code mode：agent 拿到通用工具（read/write/edit/bash/screen 等）自己写脚本完成任务，长任务交后台子 agent，崩溃后可从断点恢复；含 judge 分类器控制群聊唤醒。需要 Node 24+。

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

- 一个 bot 同时驻留多个聊天应用，共享本地 SQLite 记忆与消息日志
- code mode：agent 自写 JavaScript 脚本调用工具与 MCP 工具，在沙箱执行
- 三种唤醒机制：被 @、自主判断（可设 judge 分类器）、定时自检与例程
- 崩溃断点恢复、消息不重发，长任务交后台 children agent 处理

## 适用场景

- 在 Telegram/Slack 上让 agent 帮我找货比价、装软件、跟进待办
- 群聊里放一个只在该说话时说话的同事 bot（dev/marketing 分工）
- 用本地模型让 agent 在自己电脑上跑，数据不出机器
- 让 bot 定时盯价格、盯网页变化并发提醒

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L89: **Any model.** Log in once with a subscription you already pay for, use an API key from any of the 40+ providers pi
> L130: This is **code mode**: the agent gets a few general tools (`read`, `write`, `edit`, `bash`, `grep`, `find`, `scree

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 50 --> 527
    line [89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476, 480, 483, 487, 488]
```

2026-11-25 89 → 2026-12-24 488（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a827c8ec7d46` · [字段定义](../../DATASET.md)*
