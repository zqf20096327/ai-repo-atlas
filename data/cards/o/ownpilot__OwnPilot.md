# ownpilot/OwnPilot

⭐ 446 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ownpilot/OwnPilot) · [官网](http://ownpilot.dev/) · 个人维护

**自托管个人 AI 助手平台：自主 agent、工具编排与多模型接入**

运行在用户自己的电脑或服务器上的个人 AI 助手：浏览器与多消息渠道对话，管理任务、笔记、日历、目标等个人数据，并可自主执行工作。支持多 AI 提供商与本地模型，提供触发器、工作流、Claws 循环任务与 Pulse 巡检等自动化机制。安全上对邮件、删文件等操作先询问再执行，代码执行默认关闭。Docker 部署或源码运行，数据存于本地 PostgreSQL，MIT 许可。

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

- 支持 OpenAI/Anthropic/Google 及 OpenAI 兼容 API 与本地模型（Ollama/LM Studio）
- Web、Telegram、WhatsApp、Discord、Slack、Matrix、邮件、短信多渠道接入
- 触发器/工作流/Claws/Pulse 四类自主运行机制与审批门控
- 对外提供 MCP server 与 REST API，可运行 Claude Code、Codex、Gemini CLI

## 适用场景

- 在自己服务器上搭建数据不出本地的个人助手
- 让助手按计划或事件自动执行任务与工作流
- 通过 Telegram/Discord 等即时通讯工具与助手交互
- 统一管理任务、笔记、日历等个人数据并让助手读写

## 场景标签

`AI 助手` `工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: > A personal AI assistant that runs on your own computer or server. It talks to you in the browser and in your messe
> L34: **Chat with any model.** OpenAI, Anthropic, Google and everything that speaks the OpenAI API, also local models of 
> L44: **Tools.** The assistant works with files, the web, email, images, speech, git, a browser and much more. More come 

## 星数曲线

```mermaid
xychart-beta
    title "ownpilot/OwnPilot 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 437 --> 447
    line [438, 439, 440, 441, 442, 443, 444, 443, 446, 446]
```

2026-12-02 438 → 2026-12-31 446（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `71bf7abbbfcb` · [字段定义](../../DATASET.md)*
