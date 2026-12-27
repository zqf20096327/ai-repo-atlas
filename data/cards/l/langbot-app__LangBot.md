# langbot-app/LangBot

⭐ 27,433 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/langbot-app/LangBot) · [官网](https://space.langbot.app/cloud) · 组织维护 · 中文 README

**把 AI 机器人接入聊天平台的部署运行平台**

将 AI 助手部署到 Slack、Discord、Telegram、微信、QQ、飞书等聊天应用的开源自托管平台，支持 Workflow、Agent、知识库与插件机制。提供 Web 仪表盘管理机器人、处理器与知识库，支持流式输出、工具调用、代码沙箱、限流与敏感词过滤。可接入云端模型或 Dify、Coze、n8n、Langflow 等既有应用，并内置 MCP Server、CLI（lbctl）等供 coding agent 部署管理的结构化接口。部署方式包括云服务、桌面应用、一键脚本、Docker Compose 等。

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

- 官方维护 Discord/Telegram/Slack/LINE/QQ/微信/企业微信/飞书/钉钉共 9 类平台适配
- 接入 OpenAI/Claude/Gemini/DeepSeek 等云端模型，或经 Ollama/LM Studio 运行本地模型
- 可视化工作流画布与 n8n 流程对接，支持定时与事件触发
- 内置 MCP Server、lbctl CLI、AGENTS.md 与 llms.txt，供 agent 自动化部署管理

## 适用场景

- 在社群群里部署回答问题、维护秩序的 AI 机器人
- 让团队在 Slack/飞书里检索内部文档、总结讨论
- 把产品 FAQ 与价格放入知识库做客服问答
- 用可视化画布编排定时提醒与事件报名等工作流

## 场景标签

`聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Bring AI assistants into Slack, Discord, Telegram, WeChat, QQ, Lark and other chat apps to look after your communit
> L121: Connect major cloud models including OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Qwen / Alibaba Cloud Baili
> L131: Conversations support multi-turn context, tool calling, images and files, streaming responses and an isolated code

## 星数曲线

```mermaid
xychart-beta
    title "langbot-app/LangBot 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 18446 --> 28071
    line [19248, 19262, 19281, 19300, 19326, 19353, 19369, 19382, 19414, 19892, 20805, 22327, 23311, 24074, 24522, 24937, 25139, 25556, 25803, 26045, 26268, 26533, 26638, 26762, 26910, 27095, 27269]
```

2026-11-28 19,248 → 2026-12-27 27,269（+8,021）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bed61486b03a` · [字段定义](../../DATASET.md)*
