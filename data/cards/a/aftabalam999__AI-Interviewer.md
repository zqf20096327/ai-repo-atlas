# aftabalam999/AI-Interviewer

⭐ 15 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/aftabalam999/AI-Interviewer) · [官网](https://hiretrack-interview.vercel.app/) · 个人维护

**面向求职者的 AI 模拟面试平台：简历+JD 生成实时面试与评估反馈**

基于 MERN 栈的全栈模拟面试平台：候选人上传简历后由 AI 解析，结合职位描述生成技术/行为/情境/HR 等题型，通过 Socket.IO 进行带追问的实时面试，逐题给出评分与反馈，并可查看长时段表现记录。检索层采用分段感知的分块器与 OpenAI 嵌入（向量存于内存，不持久化）。另含独立管理员控制台，管理用户、简历、会话、系统提示词版本、分析与审计日志。需 Groq 与 OpenAI API key、MongoDB、Cloudinary、Google OAuth 凭据方可运行；免费 Groq 额度约每日 100 次请求。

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

- 简历解析 + JD 匹配评分 + 简历/作品集网页模板生成
- Socket.IO 实时面试会话，支持 AI 追问与逐题评分反馈
- RAG 检索层：分段感知分块器 + OpenAI 嵌入（内存向量存储）
- 管理员控制台：系统提示词编辑与版本恢复、审计日志

## 适用场景

- 求职前用真实简历和 JD 做针对性的模拟面试练习
- 逐题获取 AI 评分反馈并跟踪历史表现
- 团队内部部署并统一管理面试题目的系统提示词

## 场景标签

`RAG` `文档解析` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: An AI-powered mock interview platform that turns a resume and job description into a personalized, real-time interv
> L54: The retrieval layer uses a custom section-aware chunker and OpenAI embeddings. The current vector store is in-memor
> L63: - OpenAI embeddings (through LangChain) for RAG

## 星数曲线

```mermaid
xychart-beta
    title "aftabalam999/AI-Interviewer 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-18", "2026-12-31"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-01 13 → 2026-12-31 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c26e4ce23b57` · [字段定义](../../DATASET.md)*
