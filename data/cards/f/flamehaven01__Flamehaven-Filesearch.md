# flamehaven01/Flamehaven-Filesearch

⭐ 109 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/flamehaven01/Flamehaven-Filesearch) · [官网](https://flamehaven.space/work/flamehaven-filesearch/) · 个人维护

**自托管文档搜索引擎：本地索引、混合检索、可接多 LLM 生成答案**

对本地文档做索引与解析，支持 34 种文件格式，检索层提供 BM25 关键词、语义向量与混合三种模式，检索产物存储在用户自控的基础设施上，通过 Python SDK 或 FastAPI API 提供服务。答案生成为可选项，按环境变量切换 Gemini/Ollama/OpenAI/Anthropic/OpenAI 兼容后端，不配置时返回最佳文档片段。内置四道文档安全门（隐藏文本过滤、提示注入标记、外链剥离），提供带权限的 API key、OAuth2/OIDC、浏览器 Dashboard，并附 28 项攻击的可复现基准。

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

- BM25/语义/混合三种检索模式，支持英文与韩文词形
- 34 种文件格式解析，Obsidian vault 专用检索模式
- 内置哈希向量器无需下载模型，Ollama embeddings 可选
- 四道文档安全门与 28 项攻击可复现基准

## 适用场景

- 在自己的服务器上对 PDF/DOCX 等文档库做检索问答
- 个人知识库（Obsidian 笔记）的本地索引与检索
- 不依赖云端模型、仅返回文档片段的纯本地检索部署
- 需要按 API key 控制权限与配额的团队文档搜索服务

## 场景标签

`RAG` `语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: FLAMEHAVEN FileSearch indexes local documents, stores retrieval artifacts on infrastructure you control, and serves
> L24: - BM25 and hybrid retrieval over chunked document stores
> L25: - optional answer generation through Gemini, Ollama, OpenAI-compatible, OpenAI, or Anthropic providers

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/Flamehaven-Filesearch 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-22", "2026-12-27"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-28 109 → 2026-12-27 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9d698d22050b` · [字段定义](../../DATASET.md)*
