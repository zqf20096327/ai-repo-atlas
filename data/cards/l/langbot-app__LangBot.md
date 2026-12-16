# langbot-app/LangBot

⭐ 24,937 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/langbot-app/LangBot) · [官网](https://space.langbot.app/cloud) · 组织维护 · 中文 README

**把 AI 助手/Agent 接入各聊天平台的机器人框架**

自托管或云端使用的开源机器人框架，将 AI 助手接入 Discord、Telegram、Slack、QQ、微信/企业微信、飞书、钉钉等聊天应用，用于社群维护、团队内部问答与客服回复。核心机制包括可视化工作流编排、Agent 与知识库、插件/MCP/技能扩展市场、Web 控制台统一管理多平台机器人，以及异常处理、限流、敏感词过滤、调用日志监控等运营能力。聊天平台适配分官方维护与社区维护两类；官方维护列表外的平台（如 Matrix、WhatsApp）由社区适配器覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 60,102 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 支持 9 个官方维护聊天平台与多个社区适配器
- 可视化工作流画布，可接入既有 n8n/Dify/Coze/Langflow 应用
- 插件、MCP 服务器与技能的扩展市场
- 内置 MCP Server 与 lbctl CLI，供 AI agent 部署和管理实例

## 适用场景

- 在 Discord/QQ 群里用社区文档回答新成员问题
- 在企微客服和公众号里用知识库回复常见问题
- 把已建好的 Dify agent 直接接入多个聊天渠道
- 用定时/事件触发的工作流自动处理群通知与报名

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8:  Bring AI assistants into Slack, Discord, Telegram, WeChat, QQ, Lark and other chat apps to look after your communit
> L111: Connect major cloud models including OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Qwen / Alibaba Cloud Baili
> L121: Conversations support multi-turn context, tool calling, images and files, streaming responses and an isolated code

## 星数曲线

```mermaid
xychart-beta
    title "langbot-app/LangBot 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 18456 --> 25526
    line [19045, 19060, 19083, 19098, 19118, 19137, 19150, 19171, 19211, 19233, 19248, 19262, 19281, 19300, 19326, 19353, 19369, 19382, 19414, 19892, 20805, 22327, 23311, 24074, 24522, 24937]
```

2026-11-17 19,045 → 2026-12-16 24,937（+5,892）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c864615b4c1b` · [字段定义](../../DATASET.md)*
