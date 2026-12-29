# shravan606756/ASTra

⭐ 14 · Java · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/shravan606756/ASTra) · 个人维护

**为大规模 Java 代码库提供内存受限 AST 索引与混合图检索**

面向大型多模块 Java 仓库的代码检索系统：摄入管线按 AST 感知分块，通过堆压力背压控制内存占用，并独立构建图索引；检索端融合向量、BM25 与图三种方式，按仓库规模自适应调整。向量嵌入由本地 Ollama（nomic-embed-text）生成，存储于 PostgreSQL + pgvector，LLM 对话补全使用 Groq 或 OpenAI API key。以 Spring Boot 后端（REST API、Swagger UI）加交互式 CLI shell 形式提供，README 称已在 Ghidra 代码库上端到端验证，单机运行、无需分布式基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内存受限摄入：AST 感知分块 + 堆压力背压
- 向量、BM25、图三种检索方式混合并按仓库规模自适应
- 本地 Ollama 生成嵌入，pgvector 存储向量
- 提供 REST API（含 Swagger UI/OpenAPI）与交互式 CLI shell

## 适用场景

- 在单机上索引和检索超大规模多模块 Java 代码库
- 在受限内存环境下替代高内存占用的 AST/图索引方案
- 通过 CLI 交互式 shell 或 API 查询代码结构与意图

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5:  Memory-bounded AST indexing and hybrid graph retrieval for large, multi-module Java repositories.
> L17: **ASTra takes a different approach.** A scale-adaptive, memory-bounded ingestion pipeline combines AST-aware chunki

## 星数曲线

```mermaid
xychart-beta
    title "shravan606756/ASTra 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2a7cc66de30a` · [字段定义](../../DATASET.md)*
