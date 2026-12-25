# aws-samples/bedrock-chat

⭐ 1,326 · TypeScript · MIT-0 · 推送 2026-12-23 · [GitHub](https://github.com/aws-samples/bedrock-chat) · 组织维护

**基于 Amazon Bedrock 的多语言生成式 AI 聊天平台**

部署在 AWS 托管服务上的生成式 AI 平台，提供聊天、带知识库（RAG）的自定义机器人、通过机器人商店共享机器人，以及基于 Agent 的任务自动化。自定义机器人可发布为独立 API，支持导入已有 Bedrock Knowledge Base 及多租户共享 Knowledge Base。架构使用 DynamoDB、API Gateway+Lambda（FastAPI）、CloudFront+S3（React）、Cognito 认证、OpenSearch Serverless 向量检索等。通过 CloudShell 脚本或 CDK 部署，需 UNIX、Docker 和 Node.js 环境，部署约需 35 分钟，并提供 IP 限制、禁用自助注册等安全参数。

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

- 自定义知识库（RAG）机器人，可通过机器人商店共享或发布为独立 API
- Agent 功能自动调用外部工具、拆解多步骤任务
- 支持 Bedrock Knowledge Base 多租户共享模式以绕过单账户 100 个 KB 限制
- 内置 API 管理、机器人标记与使用分析等管理功能

## 适用场景

- 在 AWS 上为企业内部搭建可治理的 AI 聊天与知识库问答平台
- 构建共享给应用用户的自定义 RAG 机器人
- 用 Agent 自动化处理需要多步骤和外部信息检索的任务

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: A multilingual generative AI platform powered by Amazon Bedrock.
> L10: Supports chat, custom bots with knowledge (RAG), bot sharing via a bot store, and task automation using agents.
> L150: It's an architecture built on AWS managed services, eliminating the need for infrastructure management. Utilizing 

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/bedrock-chat 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1322 --> 1328
    line [1323, 1325, 1326, 1327, 1326, 1326]
```

2026-11-26 1,323 → 2026-12-25 1,326（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3c712ff4a823` · [字段定义](../../DATASET.md)*
