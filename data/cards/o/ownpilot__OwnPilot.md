# ownpilot/OwnPilot

⭐ 446 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ownpilot/OwnPilot) · [官网](http://ownpilot.dev/) · 个人维护

**本地运行的个人 AI 助手平台：代理执行任务并管理个人数据**

运行在用户自有计算机或服务器上的个人 AI 助手：通过浏览器与 Telegram/WhatsApp/Discord/Slack 等消息渠道对话，读写用户的任务、笔记、日历、联系人、目标等数据。核心机制包括按工作类型配置多模型与回退预算、触发器/工作流/Claws 三层自动化、MCP/扩展/SKILL.md 技能的工具扩展、以及动作前的审批确认与默认关闭的代码执行沙箱。数据存于本地 PostgreSQL，需 Docker 与 API key 或本地模型运行。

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

- 多渠道接入：Web、Telegram、WhatsApp、Discord、Slack、Matrix、邮件、短信
- 四层自动化：Triggers 触发器、Workflows 工作流、Claws 循环任务、Pulse 巡检
- 工具扩展机制：MCP 服务器、SKILL.md 技能、Composio 应用及助手自写工具
- 安全机制：动作前审批、逐语言开关的 Docker 沙箱代码执行、数据库加密

## 适用场景

- 在自己服务器上部署一个能连多种消息渠道的私人助手
- 让助手按计划或事件自动执行工作流并处理个人任务笔记
- 用本地模型保证对话数据不出本机

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > A personal AI assistant that runs on your own computer or server. It talks to you in the browser and in your messe
> L34: **Chat with any model.** OpenAI, Anthropic, Google and everything that speaks the OpenAI API, also local models of 
> L44: **Tools.** The assistant works with files, the web, email, images, speech, git, a browser and much more. More come 

## 星数曲线

```mermaid
xychart-beta
    title "ownpilot/OwnPilot 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 438 --> 447
    line [439, 440, 441, 442, 443, 444, 443, 446, 446]
```

2026-12-04 439 → 2027-01-02 446（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ed2286e39b8d` · [字段定义](../../DATASET.md)*
