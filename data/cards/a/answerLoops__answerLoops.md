# answerLoops/answerLoops

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/answerLoops/answerLoops) · [官网](https://answerloops.com) · 组织维护

**给社区/客服团队用文档自动起草回复并跟踪工单的 AI agent**

面向社区管理者、客服团队、DevRel 与开源维护者的支持工作台：从接入渠道把问题转成工单，基于团队已有的指南/FAQ/文档生成回复草稿，由独立的审校 agent 核对草稿与来源，默认人工审核后才发布。支持 Discord/Slack/GitHub/Discourse 等 9 类渠道共享一个知识库与工单队列；提供托管版（14 天试用后付费）与 AGPL-3.0 的 Docker Compose 自托管路径，并暴露 MCP、REST API 与 TypeScript SDK 供外部 agent 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 起草+独立审校 agent 的双重机制，自动回复默认关闭
- 多渠道问题汇聚为统一工单收件箱并可沉淀为知识库文章
- 网站 AI Chat 组件从已发布文档直接回答访客
- MCP 服务器、REST API、TypeSDK 与 Claude Code skills 供 agent 操作工作区

## 适用场景

- 社区重复问题由 AI 从现有文档起草回复，团队只做审核
- Discord 和 Slack 同时接入并共享一个知识库
- 在官网/文档站嵌入聊天组件回答访客
- 自托管并连接自有 LLM（含本地模型）处理社区支持

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9:  answerLoops drafts replies from your guides, FAQs, and documentation. A second AI agent checks the answers, and you
> L131: Yes. It's AGPL-3.0 and ships as a Docker Compose stack. Connect OpenAI, Anthropic, Google Gemini, Groq, Mistral, O

## 星数曲线

```mermaid
xychart-beta
    title "answerLoops/answerLoops 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-22 30 → 2026-12-21 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `13d23c579451` · [字段定义](../../DATASET.md)*
