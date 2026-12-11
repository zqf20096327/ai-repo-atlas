# Crokily/pi-durable-bot

⭐ 408 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**在聊天应用内运行的个人 AI agent，构建于已有 AI 订阅之上**

基于 pi-durable 构建的开源 bot（MIT，Node 24+，npm 分发），把个人 agent 接入 Slack、Discord、Telegram、Feishu/Lark、微信、Teams（预览）、WhatsApp（预览）等渠道。机制：code mode 下 agent 拥有 shell/文件/浏览器等通用工具并自行写脚本执行；三种唤醒方式（被提及、自主判断、定时巡查），可配 judge 分类器过滤群消息；崩溃后断点续跑，跨渠道单一记忆（本地 SQLite 日志）；长任务交给子 agent 后台处理；需人工步骤时向手机发送一次性链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- code mode：agent 自行编写并运行脚本，工具包括 read/write/edit/bash/screen 等
- 三种唤醒机制与可配置 judge 分类器（本地模型或快速分类器）
- 本地 SQLite 消息日志，跨渠道单一记忆，崩溃后续跑
- 支持订阅登录（ChatGPT/Claude 等）、40+ 提供商 API key 或本地模型

## 适用场景

- 在 Slack/Discord/Telegram 群组里放一个按职责主动响应的 bot
- 用手机指派任务，让 agent 在自己电脑上完成并只在必要时打扰
- 用已有 AI 订阅或本地模型驱动个人自动化助手，数据留在本机

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L16: Built on pi-durable
> L40: Sign in with the subscription you have, or use an API key or a local model. Choose the models.
> L86: **Any model.** Log in once with a subscription you already pay for, use an API key from any of the 40+ providers pi

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 23 --> 443
    line [58, 60, 63, 66, 69, 72, 73, 75, 78, 79, 82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 408]
```

2026-11-12 58 → 2026-12-11 408（+350）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `dfbbfeadb977` · [字段定义](../../DATASET.md)*
