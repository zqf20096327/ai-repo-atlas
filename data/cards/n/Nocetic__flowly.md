# Nocetic/flowly

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Nocetic/flowly) · [官网](https://www.useflowlyapp.com) · 组织维护

**自托管的个人 AI 代理：本地运行、自持记忆与技能**

运行在用户自己机器上的个人 AI 代理，使用用户自己的 LLM 密钥（BYOK）。核心机制包括：跨会话学习并自我修正的受治理记忆（含信任评分与知识图谱）、145 个技能库、40+ 沙箱化工具（文件 I/O、shell 审批、网页抓取、PDF/办公文档、图像生成等）。通过单一网关进程接入终端、Telegram、Discord、Slack、WhatsApp、iMessage、邮件等渠道，支持 cron 定时任务、子代理并行、双向 MCP，全进程运行在 OS 沙箱内。代理核心为 Apache 2.0，无需账号；Flowly Cloud 为可选云服务，增加原生应用、同步与托管中继。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 受治理记忆：信任评分、后台合并去重、结构化事实落入知识图谱
- 40+ 沙箱化工具与 145 个技能（39 核心 + 106 库），兼容 agentskills.io 标准
- 单一网关接入 9 类消息渠道，跨渠道共享会话记忆
- 双向 MCP：可接入任意 MCP 服务器，自身也可作为 MCP 服务器运行

## 适用场景

- 在自己的电脑或 VPS 上运行一个不依赖厂商账号的个人代理
- 通过 Telegram/Discord 等消息渠道随时与代理对话并委派任务
- 用 cron 调度自然语言提示词，结果推送到任意渠道
- 接入 MCP 服务器扩展代理能力，或在 Claude Desktop/Cursor 中调用它

## 场景标签

`AI 助手` `知识图谱` · 领域:对话与助手

## 证据(README 行号)

> L9: **Flowly is the personal AI agent you own** — it runs on _your_ machine, on _your_ LLM keys, and gets better the lon
> L67: Adapters for **OpenRouter, Anthropic, OpenAI, Google Gemini, Groq, xAI / Grok, Zhipu / GLM**, any **OpenAI-compatib
> L185: Flowly was open-source in v1.x, closed during the v2 rewrite, and is back open under **Apache 2.0**. The agent, 40

## 星数曲线

```mermaid
xychart-beta
    title "Nocetic/flowly 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-30 18 → 2026-12-29 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `50a48ded043f` · [字段定义](../../DATASET.md)*
