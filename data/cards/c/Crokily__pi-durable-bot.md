# Crokily/pi-durable-bot

⭐ 483 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**把个人 AI 代理接入你现有聊天应用的开源运行器（Pots）**

基于 pi-durable 构建的开源个人代理（MIT 许可），以 Node 包形式安装，运行在用户自己的机器上，接入 Slack、Discord、Telegram、飞书/Lark、微信与邮件等渠道，复用用户已有的订阅、API key 或本地模型。代理具备本地 SQLite 消息日志、三种唤醒机制（被叫/旁听/主动巡检）、code mode 沙箱执行、后台子代理任务与崩溃恢复。支持 Windows/macOS/Linux，需 Node 24+。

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

- 一键接入 Slack/Discord/Telegram/飞书/微信/邮件等多个渠道，跨渠道共享一份记忆
- 订阅登录（ChatGPT/Claude/Grok 等）、40+ 提供商 API key 或本地模型（Ollama/LM Studio/llama.cpp）任选
- code mode：代理自写 JavaScript 脚本调用通用工具与 MCP 工具，在沙箱中运行
- judge 分类器过滤群消息，子代理后台处理长任务，崩溃后从断点恢复

## 适用场景

- 在手机聊天应用里给代理派活，让它夜间自主完成并汇报
- 让代理盯守购物/价格监控等周期性任务
- 在团队群中作为分职责的机器人同事参与协作

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L18: Built on pi-durable
> L130: This is **code mode**: the agent gets a few general tools (`read`, `write`, `edit`, `bash`, `grep`, `find`, `scree

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 42 --> 523
    line [82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476, 480, 483]
```

2026-11-23 82 → 2026-12-22 483（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bfb29e707673` · [字段定义](../../DATASET.md)*
