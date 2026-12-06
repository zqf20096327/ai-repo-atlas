# dexisback/gaspy

⭐ 10 · TypeScript · MIT · 推送 2026-09-01 · [GitHub](https://github.com/dexisback/gaspy) · [官网](https://gaspy.amaanworks.me) · 个人维护

**基于 RAG 的客服聊天机器人，管理员可管理知识库**

Gaspy 是一个基于检索增强生成的客服聊天机器人：用户在聊天组件提问，服务端将问题嵌入后在 pgvector 支持的知识库中做余弦相似度检索，取 top 5 文档块与 top 3 问答对注入提示词并流式生成回答；检索低于 0.6 阈值时直接回复无覆盖而不调用 LLM。管理员通过 /admin 仪表盘上传 PDF/DOCX/XLSX、维护问答对、查看提问量等分析数据。技术上使用 Next.js 16、Prisma、Neon PostgreSQL，需 Google OAuth 登录与 Gemini API key；聊天为单轮，限流器为内存实现，无自动化测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检索相关性阈值门控：低相关时明确回复无覆盖而非生成
- Gemini 主用、Groq 备用的 provider 回退与指数退避重试
- 文档上传→抽取→分块→并行嵌入→pgvector 存储的摄取流水线
- 管理仪表盘含问答对管理、热门问题与未答问题分析

## 适用场景

- 为产品文档搭建可上传、可问答的客服机器人
- 用人工整理的问答对增强机器人回答
- 跟踪 unanswered 问题以补充知识库

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: Gaspy is a customer support chatbot built on retrieval-augmented generation (RAG). Users ask questions in a chat wid
> L31: At query time, the user's question is embedded and compared against all stored vectors using cosine distance. The t
> L46: |AI|Gemini Flash (chat), gemini-embedding-001 (3072-dim), Groq (fallback)|

## 星数曲线

```mermaid
xychart-beta
    title "dexisback/gaspy 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-06 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cd6a4fc02139` · [字段定义](../../DATASET.md)*
