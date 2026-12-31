# ownpilot/OwnPilot

⭐ 446 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ownpilot/OwnPilot) · [官网](http://ownpilot.dev/) · 个人维护

**自托管个人 AI 助手：代理自主执行任务并管理个人数据**

运行在用户自有电脑或服务器上的个人 AI 助手平台：通过网页及 Telegram/WhatsApp/Discord 等消息渠道对话，管理任务、笔记、日历、联系人等个人数据，并以触发器、工作流、Claws 等机制自主执行工作。接入 OpenAI/Anthropic/Google 及 Ollama、LM Studio 本地模型；工具可经 MCP 服务器、SKILL.md 技能等扩展。需要 Docker 与 AI provider API key 或本地模型；升级自 0.9 及更早版本需迁移至 PostgreSQL 18。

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

- 支持 OpenAI/Anthropic/Google 兼容 API 与 Ollama/LM Studio 本地模型
- 多渠道接入：Web、Telegram、WhatsApp、Discord、Slack、Matrix、邮件、短信
- 自动化机制：定时/事件触发器、工作流、Claws 循环任务
- MCP 服务器、SKILL.md 技能、Composio 应用扩展工具生态

## 适用场景

- 在自己服务器上运行数据不出本地（本地模型）的个人助手
- 通过消息软件随时与助手对话并委托任务
- 把工具、AI 与人工审批串联成自动化工作流

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > A personal AI assistant that runs on your own computer or server. It talks to you in the browser and in your messe
> L34: **Chat with any model.** OpenAI, Anthropic, Google and everything that speaks the OpenAI API, also local models of 
> L42: **Work without you.**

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f25385e6b5b7` · [字段定义](../../DATASET.md)*
