# veyliss/ai-localbase

⭐ 392 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/veyliss/ai-localbase) · 个人维护 · 中文 README

**本地优先的 RAG 知识库系统：把本地文档接入向量检索与大模型对话**

以 Go+Gin 为后端、React 为前端的本地优先知识库问答系统：上传 TXT/Markdown/PDF/xlsx/csv 文档后自动切分、嵌入并写入 Qdrant，检索时做动态召回、关键词覆盖重排、MMR 去冗余与低置信度二次扩召回，命中内容注入对话上下文。聊天记录存 SQLite，配置存本地 JSON，通过 Ollama 或 OpenAI 兼容接口接入模型。提供 Docker Compose 一键部署、Web 登录与 API Key 鉴权、限流，并内置 MCP Server 供外部 Agent 经 HTTP/JSON-RPC 接入；按单实例设计，不支持多后端副本共享写入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 TXT/Markdown/PDF/xlsx/csv 文档上传、解析与异步索引 Job（可查进度、可取消）
- 检索策略组合：动态召回、关键词覆盖重排、MMR 去冗余、二次扩召回、可选 Hybrid Search/Semantic Reranker/Query Rewrite/Context Compression
- 内置 MCP Server，提供工具发现、权限分级、限流、审计日志与 Agent 组合工具
- 可从现有知识库文档生成 RAG 评估数据集，用于小样本效果验证

## 适用场景

- 在本地或自托管环境搭建个人知识库问答
- 团队内部文档的检索增强问答
- 验证 RAG 检索策略与生成评估数据集
- 作为 MCP 能力后端供外部 Agent 调用

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: 一个本地优先的 AI 知识库系统（RAG），用于将本地文档接入向量检索与大模型对话流程。项目提供 Web UI，支持知识库管理、文档上传、检索增强问答、聊天记录持久化，以及基于 Ollama 或 OpenAI 兼容接口的模型接入。
> L22: - 检索增强问答：基于 Qdrant 做向量检索并把命中内容注入对话上下文
> L16: - 扩展能力：内置 MCP Server，可供外部 Agent / 工具系统接入

## 星数曲线

```mermaid
xychart-beta
    title "veyliss/ai-localbase 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 385 --> 394
    line [386, 387, 386, 388, 389, 391, 392, 393, 392, 392]
```

2026-11-12 386 → 2026-12-11 392（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0a4a2082d57d` · [字段定义](../../DATASET.md)*
