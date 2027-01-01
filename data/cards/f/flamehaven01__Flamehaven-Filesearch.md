# flamehaven01/Flamehaven-Filesearch

⭐ 109 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/flamehaven01/Flamehaven-Filesearch) · [官网](https://flamehaven.space/work/flamehaven-filesearch/) · 个人维护

**自托管文档搜索引擎：本地索引+混合检索+可选多模型答案生成**

面向需要在自己基础设施上检索文档的开发者：对 34 种文件格式做本地解析与分块索引，提供 BM25、语义、混合三种检索模式，检索产物存储在用户自控的存储（SQLite 或 PostgreSQL+pgvector）中，通过 Python SDK 或 FastAPI API 提供服务。答案生成为可选项，通过 LLM_PROVIDER 环境变量在 Gemini/Ollama/OpenAI/Anthropic/OpenAI 兼容端点间切换；不配置模型时返回最相关段落。内置四道文档安全门（隐藏文本过滤、提示注入防护、链接外泄拦截）与带权限、配额的 API key 体系。文档与向量驻留内存，大规模语料需拆分部署。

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

- 34 种文件格式本地解析，BM25/语义/混合检索，支持英韩词形与自定义同义词
- search_confidence / low_confidence / missing_words 检索置信机制
- 面向 AI agent 的段落接口：引用校验、问题记忆，适配 LangChain/LlamaIndex/Haystack/CrewAI
- 28 项攻击基准（run.py attacks）与文档级安全门（guard.py）

## 适用场景

- 自托管个人/团队知识库检索（含 Obsidian vault）
- 为 AI agent 提供带引用校验的文档段落检索
- 通过 REST API 或 Python SDK 在自有基础设施上提供文档搜索服务

## 场景标签

`文档解析` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L19: FLAMEHAVEN FileSearch indexes local documents, stores retrieval artifacts on infrastructure you control, and serves
> L25: - optional answer generation through Gemini, Ollama, OpenAI-compatible, OpenAI, or Anthropic providers
> L60: |**Answers**|Gemini, OpenAI, Anthropic, Ollama or any OpenAI-compatible server; without one you get the best passag

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/Flamehaven-Filesearch 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-22", "2027-01-01"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-12-03 109 → 2027-01-01 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a87578ed0f70` · [字段定义](../../DATASET.md)*
