# answerLoops/answerLoops

⭐ 31 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/answerLoops/answerLoops) · [官网](https://answerloops.com) · 组织维护

**把社区知识库变成 AI 自动回答的支持系统**

answerLoops 是面向社区与客服场景的开源问答系统：接入 Discord、Slack、Discourse、GitHub 等渠道，从用户维护的指南/文档生成回复草稿，并由独立的 AI 审核步骤对照来源校验；符合置信阈值的回复可自动发布（默认关闭），其余进入人工队列。同一知识库可通过聊天组件嵌入网站，还提供工单队列、知识库文章沉淀、MCP 服务器与 REST/TypeScript SDK。自托管需 Node.js 18+、Git、Docker Compose、Google OAuth 凭据与 AI provider key。许可证为 AGPL-3.0。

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

- 双 agent 流水线：草稿生成与独立 AI 来源审核
- 支持 Discord/Slack/Discourse/GitHub 等多渠道共享一个知识库与工单队列
- 提供 MCP 服务器、REST API 与 TypeScript SDK 供外部 agent 调用
- 一条命令自托管，内置 PostgreSQL 或外接数据库

## 适用场景

- 让社区成员从已有指南中获得自动回答
- 开源项目维护者减轻重复答疑负担
- 在官网嵌入基于文档的访客问答聊天
- 把团队解答沉淀为知识库文章复用

## 场景标签

`聊天机器人` `RAG` `文档问答` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L26: People join a community to learn something, solve a problem, or connect with others. A useful answer helps them do 
> L101: answerLoops uses one knowledge base to help members in your community and visitors on your website. For connected 
> L133: Yes. It's AGPL-3.0 and ships as a Docker Compose stack. Connect OpenAI, Anthropic, Google Gemini, Groq, Mistral, O

## 星数曲线

```mermaid
xychart-beta
    title "answerLoops/answerLoops 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-12"]
    y-axis "stars" 27 --> 32
    line [28, 29, 28, 29, 30, 31, 31]
```

2026-11-13 28 → 2026-12-12 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9ed56a762249` · [字段定义](../../DATASET.md)*
