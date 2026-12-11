# langbot-app/LangBot

⭐ 20,805 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/langbot-app/LangBot) · [官网](https://space.langbot.app/cloud) · 组织维护 · 中文 README

**连接 LLM 与即时通讯平台的多平台机器人开发平台**

开源的生产级 IM 机器人开发平台，将大语言模型接入 Discord、Telegram、Slack、LINE、QQ、微信/企业微信、飞书、钉钉、KOOK、Matrix 等聊天平台，支持多轮对话、工具调用、多模态输出，内置 RAG 知识库，并提供可视化 Workflow 编排（Beta）、插件生态与 Web 管理面板。通过 MCP 协议向编码类 agent 暴露管理端点，附带 lbctl CLI 与仓库内 skills 目录供程序化操作。提供 Cloud 托管、一键安装脚本、Docker Compose、Zeabur/Railway 等多种部署方式。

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

- 一套代码支持 10+ 即时通讯平台（Discord/Telegram/QQ/微信/飞书/钉钉等）
- 可视化 Workflow 画布编排：消息触发、模型/Agent/API 调用、数据存储与回复
- 内置 RAG 知识库，深度集成 Dify、Coze、n8n、Langflow、Deerflow、Weknora
- 内置 MCP 端点与 lbctl CLI，支持编码 agent 程序化管理机器人/流水线/插件

## 适用场景

- 在微信/QQ/Telegram 上部署接入自有知识库的客服机器人
- 把 n8n/Dify 工作流接入企业微信和钉钉实现业务流程自动化
- 用一个控制台统一管理多个聊天平台上的机器人
- 让编码 agent 通过 MCP/CLI 接管机器人的部署与运维

## 场景标签

`聊天机器人` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: LangBot is an **open-source, production-grade platform** for building AI-powered instant messaging bots. It connect
> L34: - **AI Conversations & Agents** — Multi-turn dialogues, tool calling, multi-modal support, streaming output. Built-
> L122: |Ollama|Local LLM|✅|

## 星数曲线

```mermaid
xychart-beta
    title "langbot-app/LangBot 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 18754 --> 20991
    line [18940, 18968, 18986, 19018, 19045, 19060, 19083, 19098, 19118, 19137, 19150, 19171, 19211, 19233, 19248, 19262, 19281, 19300, 19326, 19353, 19369, 19382, 19414, 19892, 20805, 20805]
```

2026-11-12 18,940 → 2026-12-11 20,805（+1,865）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `838eb9f7e819` · [字段定义](../../DATASET.md)*
