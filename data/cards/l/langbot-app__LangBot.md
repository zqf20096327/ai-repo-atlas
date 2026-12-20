# langbot-app/LangBot

⭐ 26,045 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/langbot-app/LangBot) · [官网](https://space.langbot.app/cloud) · 组织维护 · 中文 README

**把 AI 助手/Agent 接入聊天平台的自托管机器人框架**

面向聊天平台的开源机器人运行时：将大模型驱动的助手接入 Discord、Telegram、Slack、QQ、微信/企业微信、飞书、钉钉等渠道，承担社区问答、内部文档检索、定时任务工作流和客服应答。支持直接选模型、接入 Dify/Coze/n8n/Langflow 已有应用、本地知识库，以及可视化工作流画布；提供 Web 仪表盘管理多平台机器人、异常处理、限流、敏感词过滤与调用日志监控。部署方式包括云端、桌面应用、一键脚本、Docker Compose 及 Zeabur/Railway 等，并内置 MCP Server、lbctl CLI 与 llms.txt 供 coding agent 部署和管理实例。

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

- 官方维护 Discord/Telegram/Slack/LINE/QQ/微信/WeCom/Lark/钉钉适配器，另有 KOOK/Matrix/WhatsApp 等社区适配器
- 支持多轮上下文、工具调用、图片文件、流式输出与代码沙箱
- 可视化工作流画布与 Workspace 助手自动构建流程，可对接 n8n
- 内置 MCP Server、lbctl CLI、AGENTS.md 与 llms.txt 的 agent 管理接口

## 适用场景

- 在 QQ/微信/Discord 群里部署回答社区问题的 AI 机器人
- 在 Slack/飞书/钉钉让团队检索内部文档、总结讨论
- 把产品 FAQ 和定价建成知识库做客服自动应答
- 用定时与事件触发的工作流自动处理提醒、报名、告警转发

## 场景标签

`聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  Bring AI assistants into Slack, Discord, Telegram, WeChat, QQ, Lark and other chat apps to look after your communit
> L121: Connect major cloud models including OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Qwen / Alibaba Cloud Baili
> L131: Conversations support multi-turn context, tool calling, images and files, streaming responses and an isolated code

## 星数曲线

```mermaid
xychart-beta
    title "langbot-app/LangBot 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 18426 --> 26737
    line [19118, 19137, 19150, 19171, 19211, 19233, 19248, 19262, 19281, 19300, 19326, 19353, 19369, 19382, 19414, 19892, 20805, 22327, 23311, 24074, 24522, 24937, 25139, 25556, 25803, 26045]
```

2026-11-21 19,118 → 2026-12-20 26,045（+6,927）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d0b297d6e03d` · [字段定义](../../DATASET.md)*
