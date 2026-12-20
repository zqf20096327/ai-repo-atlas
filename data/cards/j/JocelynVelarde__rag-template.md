# JocelynVelarde/rag-template

⭐ 10 · Python · MIT · 推送 2026-05-14 · [GitHub](https://github.com/JocelynVelarde/rag-template) · [官网](https://rag-template-recommendation.streamlit.app/) · 个人维护

**Gemini+MongoDB Atlas 的 RAG 系统模板，供开发者学习搭建**

一个检索增强生成（RAG）系统模板：以 Google Gemini 生成回答与嵌入，MongoDB Atlas Vector Search 存储并检索文档向量。核心逻辑在 backend.py，提供 ingest_text 文本入库与 get_rag_response 相似度检索（top 3）后生成回答两个函数，前端可接入 Streamlit。运行需自备 MongoDB Atlas 集群（配置向量索引）与 Google Generative AI API key，属于教学性质的项目模板，面向想为应用添加事实性、最新知识的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MongoDB Atlas Vector Search 存储与检索文档嵌入
- 嵌入用 model/embeddings-001，生成用 gemini-2.5-flash
- backend.py 提供 ingest_text 与 get_rag_response 两个核心函数
- 基于 LangChain 构建，可对接 Streamlit 前端

## 适用场景

- 为应用搭建带出处、可更新知识的问答服务
- 学习 RAG 流水线：嵌入入库、相似检索、生成回答
- 评估检索质量并调优 RAG 服务部署

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: This project is a Retrieval-Augmented Generation (RAG) system template. It leverages **Google Gemini** for generatio
> L82: * `get_rag_response(query)`: Performs a similarity search for the top 3 relevant documents in MongoDB and uses the 

## 星数曲线

```mermaid
xychart-beta
    title "JocelynVelarde/rag-template 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `abab8f2a8ad5` · [字段定义](../../DATASET.md)*
