# nesall/phenixcode

⭐ 21 · C++ · MIT · 推送 2026-11-26 · [GitHub](https://github.com/nesall/phenixcode) · 个人维护

**自托管隐私优先代码库 RAG 问答助手，支持本地或云端 LLM**

面向开发者的自托管代码库问答系统：本地索引代码后，通过 HNSW 向量与 SQLite FTS5 BM25 混合检索（RRF 融合）产生上下文感知的回答。嵌入 C++ 亚毫秒查询分类器自动将请求路由到简单/中等/复杂模型层级；提供只读 agent 工具（grep、符号查找、git 查看、依赖图等）供模型追加调查；内置检索评测套件（Recall@k/MRR/NDCG）、JWT 鉴权、HTTP API 与桌面 GUI。预编译二进制分发，需自备模型服务器或云 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量+BM25 混合检索与 RRF 融合，增量索引同步
- 嵌入式 C++ 亚毫秒查询自动路由到模型层级
- 只读 agent 工具集（grep/符号/引用/git）扩展检索上下文
- 支持 llama-server、Ollama、vLLM 及 OpenAI/Anthropic 兼容 API

## 适用场景

- 在内网环境对私有代码库做问答与架构探索
- 完全离线用本地模型检索和问答代码
- 用评测套件度量代码检索质量（Recall@k/MRR/NDCG）

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: A self-hosted, privacy-first RAG and AI assistance system tailored for codebases. Index your code locally, perform h
> L43: * **Local & Cloud Models:** First-class support for `llama-server`, Ollama, vLLM, OpenAI, Anthropic, Mistral, Grok,
> L34: * **Hybrid Search (Vector + BM25):** Combines HNSW dense vector similarity with SQLite FTS5 full-text indexing usin

## 星数曲线

```mermaid
xychart-beta
    title "nesall/phenixcode 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-21 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `44f0ccb724f5` · [字段定义](../../DATASET.md)*
