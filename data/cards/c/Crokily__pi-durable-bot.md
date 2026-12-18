# Crokily/pi-durable-bot

⭐ 469 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**在聊天应用中运行的个人自主 Agent 机器人**

基于 pi-durable 构建的开源个人 Agent 机器人（MIT 许可），接入 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道，可通过订阅登录、40+ 提供商 API key、OpenAI 兼容端点或本地模型（Ollama/LM Studio/llama.cpp）驱动。核心机制：code mode 沙箱中自写脚本执行任务、SQLite 消息日志持久记忆、judge 分类器决定是否响应、后台子 Agent 分担长任务、崩溃后断点续跑。要求 Node 24+，支持 macOS/Linux/Windows。面向希望在自有机器上运行个人 Agent 的用户。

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

- 接入 Slack/Discord/Telegram/飞书/微信/邮件等多渠道，单一记忆跨渠道共享
- code mode 沙箱内自主编写并运行脚本完成任务
- judge 分类器判断消息相关性，避免频繁打扰
- 支持订阅登录、40+ API 提供商或本地模型

## 适用场景

- 在群聊里让机器人自主处理开发与信息整理任务
- 通过手机聊天应用远程指挥家里电脑执行工作
- 让机器人在聊天中主动监听并只在必要时响应

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: Built on pi-durable
> L43: Sign in with the subscription you have, or use an API key or a local model. Choose the models.
> L130: This is **code mode**: the agent gets a few general tools (`read`, `write`, `edit`, `bash`, `grep`, `find`, `scree

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 34 --> 508
    line [73, 75, 78, 79, 82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469]
```

2026-11-19 73 → 2026-12-18 469（+396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `47770a99649d` · [字段定义](../../DATASET.md)*
