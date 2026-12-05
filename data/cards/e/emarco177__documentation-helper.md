# emarco177/documentation-helper

⭐ 375 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/emarco177/documentation-helper) · [官网](https://www.udemy.com/course/langchain/) · 个人维护

**基于 RAG 回答 LangChain 文档问题的 Web 助手**

一个基于检索增强生成的文档问答 Web 应用，面向需要查询 LangChain 文档的用户。流程为：Tavily 爬取并抽取 LangChain 文档页面，经分块与预处理后用 Pinecone 建立向量索引，查询时进行上下文检索，结合会话记忆处理指代与上下文连续性，生成带来源引用的回答，前端由 Streamlit 提供聊天界面。需自备 OpenAI、Pinecone、Tavily 三个 API key，定位为 chat.langchain.com 的精简版与 LangChain/RAG 学习项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tavily 实时爬取文档 + Pinecone 向量索引的 RAG 管线
- 会话记忆实现指代消解与上下文连续性
- 回答附带来源引用
- 附带 Tavily API 与爬取功能的 Jupyter 教程笔记本

## 适用场景

- 查询 LangChain 文档问题并获得带引用的回答
- 学习 RAG 架构与向量搜索的实现方式
- 了解 Tavily 爬取与抽取 API 的用法

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L19: The **LangChain Documentation Helper** is a sophisticated AI-powered web application that serves as a slim version 
> L48: |🤖 **LLM**|OpenAI GPT|Powers the conversational AI|

## 星数曲线

```mermaid
xychart-beta
    title "emarco177/documentation-helper 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 357 --> 376
    line [363, 358, 364, 365, 367, 368, 369, 368, 369, 370, 372, 373, 374, 375]
```

2026-11-02 363 → 2026-12-05 375（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `089ecbb34a76` · [字段定义](../../DATASET.md)*
