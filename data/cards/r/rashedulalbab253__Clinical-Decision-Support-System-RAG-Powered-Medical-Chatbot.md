# rashedulalbab253/Clinical-Decision-Support-System-RAG-Powered-Medical-Chatbot

⭐ 10 · Jupyter Notebook · Apache-2.0 · 推送 2026-09-06 · [GitHub](https://github.com/rashedulalbab253/Clinical-Decision-Support-System-RAG-Powered-Medical-Chatbot) · 个人维护

**基于 RAG 的临床决策支持医疗问答机器人**

一个以 RAG 架构实现的全栈医疗问答聊天机器人：读取本地医学 PDF，经句子感知分块与 MD5 去重后嵌入为 384 维向量存入 Pinecone，检索时按相似度阈值过滤并附来源文档与页码引用，由 Groq 托管的 LLaMA 3.3 70B 生成回答。后端为 FastAPI，前端为 Vanilla JS 页面，提供会话记忆与 Docker 部署路径，需配置 Pinecone 与 Groq 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 管线：PDF 摄取、SentenceTransformers 嵌入、Pinecone 向量检索
- 检索结果附来源文档与页码引用，相似度阈值 >0.3 过滤
- 会话式多轮聊天记忆
- 提供 Docker 构建与 GitHub Actions CI/CD 推送 Docker Hub

## 适用场景

- 基于自有医学文献搭建受限域问答机器人
- 临床研究中对 LLM 回答做来源标注展示
- 作为 RAG+FastAPI+Docker 的工程参考项目

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: MediBot is an advanced **Retrieval-Augmented Generation (RAG)** powered clinical decision support chatbot. It is des
> L30: 5. **Generation:** **Groq (LLaMA 3.3 70B)** receives the user query, chat history, and context to generate a safely

## 星数曲线

```mermaid
xychart-beta
    title "rashedulalbab253/Clinical-Decision-Support-System-RAG-Powered-Medical-Chatbot 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1185805cf405` · [字段定义](../../DATASET.md)*
