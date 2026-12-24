# langbot-app/LangBot

⭐ 26,910 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/langbot-app/LangBot) · [官网](https://space.langbot.app/cloud) · 组织维护 · 中文 README

**将 AI 机器人接入聊天平台的 agents 框架**

LangBot 是一个自托管或云部署的开源机器人平台，把 AI 助手接入 Discord、Telegram、Slack、QQ、微信/企业微信、飞书、钉钉等聊天应用，用于社区维护、团队内部文档查询、定时任务和客服问答。核心机制包括：可视化工作流画布（可接 n8n）、知识库问答、Web 控制台管理多平台机器人、插件/MCP/Skills 扩展市场。运行层面提供异常处理、限率、访问控制、敏感词过滤与调用日志监控。部署方式包括云端、桌面安装包、一键脚本与 Docker Compose。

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

- 官方维护 9 个聊天平台适配，社区维护 KOOK、Matrix、WhatsApp 等更多
- 接入云端模型与本地 Ollama/LM Studio，可直连 Dify/Coze/n8n/Langflow 应用
- 可视化工作流画布与知识库，Web 控制台管理多平台机器人
- 内置 MCP Server、lbctl CLI 与 AGENTS.md，支持 AI agent 部署和管理实例

## 适用场景

- 在 Discord/QQ 群里让机器人依据社区文档回答新成员问题
- 接入企业微信或钉钉让同事在聊天中检索内部文档、总结讨论
- 把产品 FAQ 和价格放进知识库做企微客服自动应答
- 用定时与事件触发的工作流自动发提醒、收集报名、转发告警

## 场景标签

`聊天机器人` `文档问答` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L121: Connect major cloud models including OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Qwen / Alibaba Cloud Baili
> L131: Conversations support multi-turn context, tool calling, images and files, streaming responses and an isolated code
> L22: LangBot web dashboard showing the workflow editor, live debug chat, monitoring, and model settings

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `50302e3baeed` · [字段定义](../../DATASET.md)*
