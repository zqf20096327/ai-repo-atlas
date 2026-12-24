# langbot-app/LangBot

⭐ 26,762 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/langbot-app/LangBot) · [官网](https://space.langbot.app/cloud) · 组织维护 · 中文 README

**把 AI 机器人接入聊天平台的部署运行时，支持多模型与插件**

自托管的聊天机器人运行时：将 LLM/Agent 接入 Discord、Telegram、Slack、QQ、微信、企业微信、飞书、钉钉等聊天平台，提供 Web 控制台统一管理 Bot、处理器（Chat/Agent/Workflow）与知识库。支持工作流编排（可视化画布或复用 n8n 流程）、多轮上下文、工具调用、流式响应、代码沙箱，并提供异常处理、限流、敏感词过滤、调用日志监控、多用户角色协作与 CSV 导出。部署方式含云服务、桌面应用、一键脚本与 Docker Compose。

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

- 9 个官方维护的聊天平台适配（Discord/Telegram/Slack/LINE/QQ/WeChat/WeCom/Lark/DingTalk）
- 可接入 Dify、Coze、n8n、Langflow 已有应用，支持 MCP 外部工具
- 可视化 Workflow 画布与 Workspace 助手自动生成流程
- 内置 MCP Server、lbctl CLI、llms.txt 与 AGENTS.md 供 AI Agent 部署管理

## 适用场景

- 在 QQ/Discord 群里做基于社区文档的问答机器人
- 把团队知识库接入企业微信或公众号做客服应答
- 定时提醒、报名、告警转发等例行任务的自动化流程
- 让 Claude Code/Cursor 等 coding agent 自动完成 LangBot 的安装配置

## 场景标签

`聊天机器人` `工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L8:  Bring AI assistants into Slack, Discord, Telegram, WeChat, QQ, Lark and other chat apps to look after your communit
> L122: Connect major cloud models including OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Qwen / Alibaba Cloud Baili
> L132: Conversations support multi-turn context, tool calling, images and files, streaming responses and an isolated code

## 星数曲线

```mermaid
xychart-beta
    title "langbot-app/LangBot 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18412 --> 27521
    line [19171, 19211, 19233, 19248, 19262, 19281, 19300, 19326, 19353, 19369, 19382, 19414, 19892, 20805, 22327, 23311, 24074, 24522, 24937, 25139, 25556, 25803, 26045, 26268, 26533, 26638, 26762]
```

2026-11-25 19,171 → 2026-12-24 26,762（+7,591）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `03899f6a9e83` · [字段定义](../../DATASET.md)*
