# aws-samples/bedrock-chat

⭐ 1,326 · TypeScript · MIT-0 · 推送 2026-12-30 · [GitHub](https://github.com/aws-samples/bedrock-chat) · 组织维护

**面向企业的 Amazon Bedrock 生成式 AI 聊天平台**

基于 Amazon Bedrock 的多语言生成式 AI 平台，提供聊天、带知识库（RAG）的自定义机器人、机器人商店分享以及 Agent 任务自动化。通过 CloudFormation/CDK 一键部署到 AWS 托管服务（DynamoDB、Lambda、Cognito、OpenSearch Serverless 等），支持多租户 Knowledge Base、API 发布、使用分析与 IP/注册管控等管理功能，V3 版本需要按迁移指南升级否则旧机器人不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义机器人支持指令与知识库（RAG），可经 bot store 分享或发布为独立 API
- 多租户模式共享 Knowledge Base，绕过单账户 100 个 KB 限制
- Agent 功能调用外部工具、多步骤拆解复杂任务
- 支持 Claude、Nova、Mistral、DeepSeek、Llama 等模型清单

## 适用场景

- 搭建企业内部生成式 AI 聊天与知识库问答平台
- 创建并分享带私有知识（RAG）的定制机器人
- 通过 Agent 自动化执行多步骤任务
- 管理多租户 Knowledge Base 与机器人使用治理

## 场景标签

`聊天机器人` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L9: A multilingual generative AI platform powered by Amazon Bedrock.
> L10: Supports chat, custom bots with knowledge (RAG), bot sharing via a bot store, and task automation using agents.
> L150: It's an architecture built on AWS managed services, eliminating the need for infrastructure management. Utilizing 

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/bedrock-chat 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-31"]
    y-axis "stars" 1322 --> 1328
    line [1323, 1325, 1326, 1327, 1326, 1326]
```

2026-12-02 1,323 → 2026-12-31 1,326（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5e8a77f986ba` · [字段定义](../../DATASET.md)*
