# notadev-iamaura/OneRAG

⭐ 127 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/notadev-iamaura/OneRAG) · [官网](https://demo-frontend-production-3c93.up.railway.app/playground) · 个人维护 · 中文 README

**可换组件的生产级 RAG 框架：检索对比与引文核验**

Python/FastAPI 实现的 RAG 框架，提供两种形态：Docker 运行的 Full API 服务器（Weaviate 混合检索 + REST/OpenAI 兼容接口 + Swagger UI）与免 Docker 的本地 CLI 聊天（ChromaDB 本地文件）。向量库、LLM、重排器、缓存、查询路由均可经环境变量或 YAML 一行切换；流水线覆盖查询路由/扩展/检索/缓存/重排/生成/PII 掩码，含 GraphRAG、Agent（工具与 MCP）与韩语检索配置。Playground 支持最多三套检索配置并排对比，并核对答案引文是否在原文中出现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种 Vector DB 与 6 种 LLM 经环境变量一行切换
- OpenAI 兼容 API（/v1/chat/completions，流式支持）
- Playground 三配置并排对比与原文引文核验
- 分级配置（Basic/Standard/Advanced）与 GraphRAG、Agent 模块

## 适用场景

- 用自己文档对比不同检索方式与模型，并核对答案出处
- 搭建可替换后端组件的文档问答 API 服务
- 无 Docker 环境下快速跑通本地 RAG 聊天体验
- 构建含 GraphRAG 与工具调用 Agent 的高级问答系统

## 场景标签

`RAG` `文档问答` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L147: |**검색 Provider**|Weaviate, Chroma, Pinecone, Qdrant, pgvector, MongoDB, Grok Collections|환경변수 1줄|
> L148: |**LLM**|Google Gemini, OpenAI, Anthropic Claude, OpenRouter, Ollama, Requesty|환경변수 1줄|
> L155: |**Agent**|도구 실행, MCP 프로토콜|YAML 설정|

## 星数曲线

```mermaid
xychart-beta
    title "notadev-iamaura/OneRAG 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-12-16", "2026-12-17"]
    y-axis "stars" 124 --> 128
    line [125, 126, 127, 127]
```

2026-11-18 125 → 2026-12-17 127（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `100d8ae43e46` · [字段定义](../../DATASET.md)*
