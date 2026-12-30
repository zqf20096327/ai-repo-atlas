# aws-samples/bedrock-chat

⭐ 1,326 · TypeScript · MIT-0 · 推送 2026-12-27 · [GitHub](https://github.com/aws-samples/bedrock-chat) · 组织维护 · 中文 README

**基于 Amazon Bedrock 的多语言生成式 AI 聊天平台**

构建在 AWS 托管服务上的生成式 AI 平台，提供聊天、带知识库的自定义机器人（RAG）、机器人商店共享与 Agent 任务自动化；自定义机器人可发布为独立 API，并支持导入已有的 Amazon Bedrock Knowledge Base，多租户模式绕开单账号 100 个知识库上限。通过 CloudShell 一键脚本或 CDK 部署，后端为 API Gateway+Lambda（FastAPI），前端 React，认证用 Cognito，检索后端为 OpenSearch Serverless。部署需在支持 Bedrock 与 OpenSearch Serverless 的区域进行。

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

- 自定义机器人支持指令与 RAG 知识，可经 bot store 共享或发布为独立 API
- Agent 功能可调用外部工具并将任务拆分为多步处理
- 知识库多租户模式以 Bot ID 元数据过滤共享知识库中的文件
- 部署参数支持 IP 限制、邮箱域名限制、关闭自助注册等安全配置

## 适用场景

- 为团队或企业搭建基于 Bedrock 模型的聊天平台
- 让员工用自有文档创建可共享的知识问答机器人
- 通过 Agent 自动化处理需要多步检索的复杂任务

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: A multilingual generative AI platform powered by Amazon Bedrock.
> L10: Supports chat, custom bots with knowledge (RAG), bot sharing via a bot store, and task automation using agents.
> L158: - Amazon Bedrock Knowledge Bases: Provides a managed interface for Retrieval-Augmented Generation (RAG), offering 

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/bedrock-chat 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-30"]
    y-axis "stars" 1322 --> 1328
    line [1323, 1325, 1326, 1327, 1326, 1326]
```

2026-12-01 1,323 → 2026-12-30 1,326（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `85b87723dcf6` · [字段定义](../../DATASET.md)*
