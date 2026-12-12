# langbot-app/LangBot

⭐ 22,327 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/langbot-app/LangBot) · [官网](https://space.langbot.app/cloud) · 组织维护 · 中文 README

**把 AI 助手接入聊天平台的 IM 机器人平台**

面向 LLM 时代的即时通讯机器人平台：将 AI 助手接入 Slack、Discord、Telegram、微信/QQ、飞书、钉钉等聊天应用，提供工作流编排、Agent、知识库与插件系统。官方维护 9 个平台适配器，另有 KOOK、Matrix 等 4 个社区适配器；模型侧接入主流云厂商与本地运行时，可挂载 Dify/Coze/n8n/Langflow 应用与 MCP 工具。部署支持云服务、一键脚本、Docker Compose 及 Zeabur/Railway/Kubernetes；带 Web 控制台、限流与敏感词过滤、调用日志监控、角色协作与 CSV 导出，Apache 2.0 许可并提供企业支持。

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

- 官方维护 Discord/Telegram/Slack/LINE/QQ/微信/WeCom/飞书/钉钉适配器
- 支持接入云模型、本地模型（Ollama/LM Studio）及 Dify/Coze/n8n/Langflow 应用
- 可视化工作流画布、知识库与扩展市场（插件/MCP/Skills）
- 内置 MCP Server 与 lbctl CLI，供编程代理部署管理实例

## 适用场景

- 在社群群里让机器人依据社区文档回答新人提问
- 团队在 Slack/飞书内检索内部文档、总结讨论
- 把产品 FAQ 与定价放进知识库做企微客服问答
- 按时间或平台事件触发定时提醒、报名、告警转发工作流

## 场景标签

`聊天机器人` `工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L8:  Bring AI assistants into Slack, Discord, Telegram, WeChat, QQ, Lark and other chat apps to look after your communit
> L109: Connect major cloud models including OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Qwen / Alibaba Cloud Baili
> L119: Conversations support multi-turn context, tool calling, images and files, streaming responses and an isolated code

## 星数曲线

```mermaid
xychart-beta
    title "langbot-app/LangBot 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 18633 --> 22662
    line [18968, 18986, 19018, 19045, 19060, 19083, 19098, 19118, 19137, 19150, 19171, 19211, 19233, 19248, 19262, 19281, 19300, 19326, 19353, 19369, 19382, 19414, 19892, 20805, 22327]
```

2026-11-13 18,968 → 2026-12-12 22,327（+3,359）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b0e03ca69c40` · [字段定义](../../DATASET.md)*
