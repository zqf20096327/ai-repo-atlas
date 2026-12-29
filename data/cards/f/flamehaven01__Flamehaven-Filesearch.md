# flamehaven01/Flamehaven-Filesearch

⭐ 109 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/flamehaven01/Flamehaven-Filesearch) · [官网](https://flamehaven.space/work/flamehaven-filesearch/) · 个人维护

**自托管文档检索引擎：本地索引+混合检索+可选 LLM 答案**

自托管 RAG 文档搜索引擎：本地解析 34 种文件格式（PDF/DOCX/XLSX/LaTeX/图片等），提供 BM25、语义与混合三种检索模式，内置基于词哈希的向量器（无需下载模型），可选接入 Gemini/Ollama/OpenAI/Anthropic/OpenAI 兼容后端生成答案，不接模型时返回最佳段落。通过 Python SDK、FastAPI REST API 与浏览器仪表板提供服务，支持 SQLite/PostgreSQL+pgvector 存储、API key 权限与配额、OAuth2/OIDC，并为 LangChain/LlamaIndex/Haystack/CrewAI 提供适配器。文档与索引常驻内存，可按容量分片。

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

- 34 种文件格式的本地解析与索引（34 formats）
- BM25/语义/混合三种检索模式，附 search_confidence 置信度与 missing_words 提示
- 四种 LLM 后端经单环境变量切换，无模型时返回最佳段落
- 针对文档来源的四道安全闸门（隐藏文本剔除、提示注入标记、外泄防护）与 28 项攻击基准

## 适用场景

- 在自己的服务器上索引本地文档并提供搜索 API
- 为 AI agent 提供带引用校验的检索通道（最多 20 个段落）
- 检索 Obsidian 笔记库（frontmatter、别名、wikilink）
- 离线环境下用 Ollama 本地模型生成文档问答

## 场景标签

`RAG` `文档解析` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L19: FLAMEHAVEN FileSearch indexes local documents, stores retrieval artifacts on infrastructure you control, and serves
> L25: - optional answer generation through Gemini, Ollama, OpenAI-compatible, OpenAI, or Anthropic providers
> L53: |**Search modes**|Keyword (BM25), semantic (vectors; similar spelling counts, so a typing error still finds the wor

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/Flamehaven-Filesearch 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-22", "2026-12-29"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-30 109 → 2026-12-29 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b3d0887eab95` · [字段定义](../../DATASET.md)*
