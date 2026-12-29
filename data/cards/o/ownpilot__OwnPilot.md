# ownpilot/OwnPilot

⭐ 443 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ownpilot/OwnPilot) · [官网](http://ownpilot.dev/) · 组织维护

**自托管隐私优先的个人 AI 助手平台：自主 agent + 工具编排**

运行在用户自己的电脑或服务器上的个人 AI 助手平台：浏览器与多消息渠道（Telegram/WhatsApp/Discord/Slack/Matrix/邮件/SMS）对话，集中管理任务、笔记、日历、联系人与目标。支持多家模型服务商与本地模型，可为不同工作设定模型、回退与预算；工具可经 MCP 服务器、扩展、SKILL.md 技能、Composio 应用接入，并提供定时触发、工作流、循环任务、多 agent 协作等自动化机制。行动前需确认、代码执行默认关闭、数据存于本地数据库。需 Docker 或从源码运行，数据库为 PostgreSQL。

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

- 多渠道接入：Web、Telegram、WhatsApp、Discord、Slack、Matrix、邮件、SMS，配对密钥绑定身份
- 工具编排：MCP、扩展、SKILL.md 技能、Composio、助手自写工具，四小工具发现其余工具
- 自动化机制：定时/事件/条件/webhook 触发、工作流、Claws 循环任务、souls 多 agent 协作
- 安全机制：行动前确认、代码执行默认关闭（Docker 容器隔离、无网络）、凭据加密存储

## 适用场景

- 在自己的服务器上部署一个只属于自己的 AI 助手，管理任务笔记和日程
- 通过 Telegram 或 WhatsApp 随时与助手对话并让它代办事务
- 把重复工作配置成定时任务或工作流自动执行
- 用本地模型运行助手让数据不出本机

## 场景标签

`AI 助手` `工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A personal AI assistant that runs on your own computer or server. It talks to you in the browser and in your messe
> L34: **Chat with any model.** OpenAI, Anthropic, Google and everything that speaks the OpenAI API, also local models of 
> L40: **Tools.** The assistant works with files, the web, email, images, speech, git, a browser and much more. More come 

## 星数曲线

```mermaid
xychart-beta
    title "ownpilot/OwnPilot 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 436 --> 445
    line [437, 438, 439, 440, 441, 442, 443, 444, 443, 443]
```

2026-11-30 437 → 2026-12-29 443（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `8d161377b9da` · [字段定义](../../DATASET.md)*
