# flamehaven01/Flamehaven-Filesearch

⭐ 109 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/flamehaven01/Flamehaven-Filesearch) · [官网](https://flamehaven.space/work/flamehaven-filesearch/) · 个人维护

**自托管 RAG 文档搜索引擎：34 种格式检索+多 LLM 答案生成**

自托管的本地文档搜索引擎：对本地文档做解析与索引，支持 34 种文件格式，提供 BM25、语义与混合检索，检索产物存放在用户自控的基础设施上。答案生成可通过环境变量切换 Gemini、Ollama、OpenAI/兼容端点或 Anthropic，未配置模型时返回最佳段落。交付形态包括 Python SDK、FastAPI API、浏览器 Dashboard 与 Docker 部署；内置四级文档安全门（隐藏文本剔除、提示标记、链接/图片出站限制）、带权限的 API key 与 OAuth2/OIDC，并附 28 项攻击基准。限制：文档与向量驻留内存，无模型时仅返回段落。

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

- 34 种文件格式解析与 BM25/语义/混合三种检索模式
- 环境变量一键切换 Gemini/Ollama/OpenAI/Anthropic 等答案生成后端
- 四级文档安全门与 28 项可复现攻击基准
- LangChain、LlamaIndex、Haystack、CrewAI 适配器

## 适用场景

- 自托管知识库并保持索引数据在自己控制的基础设施上
- 为 AI agent 提供带引用核查的段落检索接口
- 用 Ollama 本地模型在离线环境生成文档问答答案
- 对 Obsidian vault 做笔记级检索

## 场景标签

`RAG` `文档问答` `语义搜索` `文档解析` · 领域:知识与检索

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c42931c71b0f` · [字段定义](../../DATASET.md)*
