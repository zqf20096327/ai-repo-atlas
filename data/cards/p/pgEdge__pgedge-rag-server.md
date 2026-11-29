# pgEdge/pgedge-rag-server

⭐ 57 · Go · PostgreSQL · 推送 2026-11-16 · [GitHub](https://github.com/pgEdge/pgedge-rag-server) · [官网](https://docs.pgedge.com/pgedge-rag-server/) · 组织维护

**基于 PostgreSQL/pgvector 提供 RAG 问答的 API 服务器**

一个读取 PostgreSQL 数据库（经 pgvector）内容并执行检索增强生成的 API 服务器：支持多条可配置流水线、向量相似度与 BM25 混合检索，接入 OpenAI/Anthropic/Gemini/Voyage/Ollama 等嵌入与 LLM 提供方，带 token 预算控制、SSE 流式响应与 TLS 支持。需自行从源码构建二进制，编写 YAML 配置文件并准备外部 PostgreSQL 与 API key 后运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | PostgreSQL |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：向量相似度 + BM25 文本匹配
- 多流水线，嵌入与 LLM 提供方可配置
- 支持 SSE 流式响应与 token 预算管理
- -openapi 选项可输出 OpenAPI v3 规范

## 适用场景

- 对存储在 PostgreSQL 中的文档做检索问答
- 自建带流式输出的 RAG API 服务
- 通过本地 LLM 提供方在私有环境运行 RAG

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L22: The pgEdge RAG Server is a simple API server for performing Retrieval-Augmented Generation (RAG) of text based on c
> L28: - Multiple RAG pipelines with configurable embedding and LLM providers
> L30: - Support for OpenAI, Anthropic, Google Gemini, Voyage, and Ollama LLM

## 星数曲线

```mermaid
xychart-beta
    title "pgEdge/pgedge-rag-server 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-29"]
    y-axis "stars" 56 --> 59
    line [57, 58, 57, 58, 57, 57]
```

2026-10-27 57 → 2026-11-29 57（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `72e1bbd1e41f` · [字段定义](../../DATASET.md)*
