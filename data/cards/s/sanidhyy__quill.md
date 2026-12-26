# sanidhyy/quill

⭐ 28 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sanidhyy/quill) · [官网](https://ai-quill.vercel.app/) · 个人维护

**面向学生的与 PDF 文件对话的 SaaS 应用**

基于 Next.js/React/TypeScript 的 Web 应用，用户上传 PDF 后可向 AI 提问并得到回答，附带 Pro 付费计划（Stripe 集成）。认证通过 Kinde，文件上传使用 Uploadthing，数据库为 Neon PostgreSQL（Prisma ORM），向量存储依赖 Pinecone，PDF 解析用 pdf-parse/react-pdf，LLM 调用经 OpenAI SDK 与 LangChain。本地运行需配置 Git、NodeJS 及多个第三方服务的 API 密钥环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上传 PDF 后向 AI 提问的聊天界面
- Kinde 认证、Stripe 订阅付费、Uploadthing 文件上传集成
- Pinecone 向量检索 + LangChain + OpenAI 组成 RAG 链路
- Neon PostgreSQL + Prisma 数据存储

## 适用场景

- 把课件或论文 PDF 上传后用自然语言提问
- 学生搭建自己的 PDF 问答站点
- 学习 Next.js + LangChain 全栈 RAG 应用的实现方式

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: # Quill - The SaaS for Students
> L141: React JS Next JS Typescript Tailwind CSS Vercel Postgresql
> L155: - @ai-sdk/openai: ^4.0.118

## 星数曲线

```mermaid
xychart-beta
    title "sanidhyy/quill 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-27 27 → 2026-12-26 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a57370ff2744` · [字段定义](../../DATASET.md)*
