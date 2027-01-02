# emarco177/documentation-helper

⭐ 387 · Jupyter Notebook · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/emarco177/documentation-helper) · [官网](https://www.udemy.com/course/langchain/) · 个人维护

**基于 RAG 的 LangChain 文档问答助手参考实现**

该项目是 chat.langchain.com 的简化版参考实现：用 Tavily 抓取并抽取 LangChain 文档页面，经分块与预处理后通过 Pinecone 建立向量索引，查询时进行上下文感知检索，并借助会话记忆做指代消解，最终由 OpenAI GPT 生成带来源引用的回答，前端为 Streamlit 聊天界面。安装依赖 uv 与 OpenAI、Pinecone、Tavily 三个 API key，需先运行 ingestion.py 完成文档入库再启动应用。README 定位为学习 RAG 架构、LangChain 框架与向量检索的教学工具。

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

- RAG 流水线：Tavily 抓取→分块→Pinecone 向量索引→检索→生成
- 会话记忆支持指代消解与上下文连续性
- 回答附带来源引用
- 附 Tavily API 与爬取功能的 Jupyter 教程笔记本

## 适用场景

- 向 LangChain 文档提问并获得带出处的回答
- 学习 RAG 架构的完整实现流程
- 参考 Tavily 爬取与向量入库的集成方式

## 场景标签

`文档问答` `RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L19: The **LangChain Documentation Helper** is a sophisticated AI-powered web application that serves as a slim version 
> L30: 6. 🧠 **Context-Aware Generation**: Provides accurate, contextual answers with source citations
> L128: This project is designed as a learning tool for understanding:

## 星数曲线

```mermaid
xychart-beta
    title "emarco177/documentation-helper 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 372 --> 388
    line [373, 374, 375, 377, 380, 381, 382, 383, 384, 386, 387, 387]
```

2026-12-03 373 → 2027-01-02 387（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0e0828e2bd24` · [字段定义](../../DATASET.md)*
