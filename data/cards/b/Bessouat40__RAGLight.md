# Bessouat40/RAGLight

⭐ 671 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Bessouat40/RAGLight) · [官网](https://raglight.mintlify.app/) · 个人维护

**模块化 RAG 框架：可插拔 LLM/嵌入/向量库的检索增强生成管线**

RAGLight 4 是一个小型类型化的 Python 工具包，用于组装经典与 agentic 检索增强生成管线。核心包无第三方运行时依赖，通过结构化协议注入 LLM、嵌入模型与向量库。内置集成覆盖 Ollama、OpenAI、Gemini、Bedrock、Mistral、LM Studio、Hugging Face、Chroma、Qdrant，支持语义/BM25/混合检索、目录摄取、会话与流式输出；Agentic 管线提供 retrieve 等工具、`[n]` 引用编号与可选 MCP 适配器；`raglight serve` 可将管线部署为带租户隔离的 HTTP API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核心包零第三方运行时依赖，组件经结构化协议注入
- Agentic 管线：retrieve/describe_knowledge_base/read_document 工具与每块 `[n]` 引用编号
- 可选 MCP 适配器接入外部工具（`raglight[agentic-mcp]`）
- `raglight serve` 提供 API key 角色、租户范围与 SSE 流式 HTTP API

## 适用场景

- 为自有文档库搭建可更换 LLM/向量库后端的 RAG 应用
- 构建带引用编号与多步工具调用的 agentic 检索问答
- 用 raglight serve 把 RAG 管线部署为多租户 HTTP 服务

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L6: RAGLight 4 is a small, typed Python toolkit for composing classic and agentic
> L9: store, and optional behavior through public structural protocols.

## 星数曲线

```mermaid
xychart-beta
    title "Bessouat40/RAGLight 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-18"]
    y-axis "stars" 670 --> 675
    line [674, 672, 671, 671]
```

2026-11-19 674 → 2026-12-18 671（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bf501a75275c` · [字段定义](../../DATASET.md)*
