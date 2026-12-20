# Crokily/pi-durable-bot

⭐ 476 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护

**在已有聊天应用中运行的开源个人 AI agent（Pots）**

基于 pi-durable 构建的开源个人 agent：接入 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道，订阅登录或 API key 或本地模型驱动，主动感知群聊消息并自主决定响应。机制上含统一收件箱（SQLite 日志 + SQL 查询）、judge 分类器判断是否介入、code mode 自写脚本执行任务、后台子 agent 处理长任务、崩溃后断点续跑。Node 24+ 运行，MIT 许可，需自备运行机器。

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
- 模型灵活：订阅登录、40+ 提供商 API key、OpenAI 兼容端点或本地模型
- code mode：agent 自行编写并运行 JavaScript 脚本调用通用工具与 MCP 工具
- 断点续跑、后台子 agent、跨渠道统一记忆

## 适用场景

- 在群聊里当同事：听到相关消息自动接活并汇报
- 手机上下达任务，它独立完成只在必要时找你确认
- 在自家电脑上跑一个数据不出本地的私人 agent

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L43: Sign in with the subscription you have, or use an API key or a local model. Choose the models.
> L128: It has a real machine with a shell, files, the internet, and a screen it uses like a person: the browser and the a

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 39 --> 515
    line [78, 79, 82, 89, 94, 98, 103, 105, 106, 112, 146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476]
```

2026-11-21 78 → 2026-12-20 476（+398）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `df95a2937961` · [字段定义](../../DATASET.md)*
