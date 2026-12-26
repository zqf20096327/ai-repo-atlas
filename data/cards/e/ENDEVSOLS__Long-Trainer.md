# ENDEVSOLS/Long-Trainer

⭐ 30 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/ENDEVSOLS/Long-Trainer) · [官网](https://endevsols.com/open-source/longtrainer) · 组织维护

**Python 多租户 RAG 框架：5 行代码搭建文档问答机器人**

基于 LangChain 构建的 Python RAG 框架，将文档转化为多租户聊天机器人：内置 bot 隔离、MongoDB 持久化记忆（支持 Fernet 加密）、FAISS 向量检索、同步/异步流式响应、LangGraph agent 模式与自定义工具接入。提供 Python SDK、CLI 与 FastAPI 服务三种使用方式；支持 PDF/DOCX 等标准格式及 S3、Confluence、网页抓取等多源文档摄取。需 Python 3.11+ 与运行中的 MongoDB；Python REPL 工具无沙箱隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户 bot 隔离管理与 MongoDB 持久化加密记忆
- RAG（LCEL 链）与 Agent（LangGraph）双模式，支持自定义 @tool
- FAISS/Pinecone/Chroma/Qdrant/Milvus 等多向量库后端
- CLI 零代码初始化与 FastAPI REST 服务（含 Swagger UI）

## 适用场景

- 为企业多个部门分别搭建隔离的文档问答机器人
- 接入自有工具构建可调用搜索/代码执行的 agent
- 通过 REST API 将文档问答能力嵌入现有服务

## 场景标签

`RAG` `聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L38: Built on top of LangChain, LongTrainer handles the hard parts that every production RAG system needs: **multi-bot i
> L81: Research and coding require `TAVILY_API_KEY`. All agent purposes require a tool-calling model; configure its creden
> L278: - ✅ **Dual Mode:** RAG (LCEL chain) for simple Q&A, Agent (LangGraph) for tool calling

## 星数曲线

```mermaid
xychart-beta
    title "ENDEVSOLS/Long-Trainer 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-18", "2026-12-26"]
    y-axis "stars" 29 --> 32
    line [30, 31, 30, 30]
```

2026-11-27 30 → 2026-12-26 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `130fde000016` · [字段定义](../../DATASET.md)*
