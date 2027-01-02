# answerLoops/answerLoops

⭐ 35 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/answerLoops/answerLoops) · [官网](https://answerloops.com) · 组织维护

**用自有文档为社区自动起草回复并跟踪工单的 AI 客服系统**

answerLoops 将社区问题转化为有文档依据的回复：一个 AI agent 从指南、FAQ、文档生成回复草稿，第二个 AI agent 核对草稿与来源的一致性，由团队审核、编辑或驳回后才发布，自动回复默认关闭。支持将各渠道问题以工单形式从首条消息跟踪到解决，并将解决结果沉淀为可复用知识。提供云服务与 Docker Compose 自托管两种方式，需 Node.js 18+、Docker、Google OAuth 凭据与 AI provider key。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 agent 机制：草稿生成 + 来源一致性核查，人工审核后才发布
- 接入 Discord、Slack、Discourse、Telegram 等 9 类社区渠道
- 知识来源支持文档上传、GitHub 与 Notion 导入
- 通过 MCP、REST API、TypeScript SDK 接入自有 agent

## 适用场景

- 让 AI 从既有文档起草社区回复，团队审核后发布
- 把 Discord、Slack 等渠道的问题统一为工单跟踪
- 将解决了的问题沉淀为可复用知识库
- 自托管部署在企业自有基础设施上

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L28: answerLoops drafts replies directly from your guides, FAQs, and documentation. A second AI agent checks each draft 
> L22: answerLoops turns a community question into a documented answer, reviewed by AI and approved by your team
> L72: Run answerLoops on your own infrastructure using Docker Compose:

## 星数曲线

```mermaid
xychart-beta
    title "answerLoops/answerLoops 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-12-03 31 → 2027-01-02 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbcd1cd74682` · [字段定义](../../DATASET.md)*
