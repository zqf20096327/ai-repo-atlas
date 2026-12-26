# flamehaven01/Flamehaven-Filesearch

⭐ 109 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/flamehaven01/Flamehaven-Filesearch) · [官网](https://flamehaven.space/work/flamehaven-filesearch/) · 个人维护

**自托管文档 RAG 搜索引擎：本地索引+混合检索+多后端生成**

自托管文档搜索引擎：本地解析 34 种文件格式建立索引，检索层支持 BM25、向量与混合排序，并输出 search_confidence、low_confidence 与 missing_words 等可信度字段；答案生成可选 Gemini/Ollama/OpenAI/Anthropic/OpenAI 兼容端点，未配置时返回最佳段落。部署走 Docker 或 pip 安装，提供 Python SDK、FastAPI REST API 与浏览器 Dashboard，带 API key 权限/配额与四层文档安全门（防隐藏文本、防注入、防数据外带）。所有文档与向量驻留内存，大库需分片。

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

- 34 种文件格式本地解析与 BM25/语义/混合检索
- 四类 LLM 后端经单一环境变量切换，未配置时返回最佳段落
- 四层文档安全门与 28 项攻击基准测试（可重复）
- LangChain/LlamaIndex/Haystack/CrewAI 适配器与 Obsidian vault 支持

## 适用场景

- 在自有服务器上索引团队文档并提供搜索 API
- 基于 Obsidian 笔记库做本地知识检索
- 需要带权限与配额控制的文档问答服务
- 不想依赖云端 LLM 时用 Ollama 本地生成答案

## 场景标签

`RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: FLAMEHAVEN FileSearch indexes local documents, stores retrieval artifacts on infrastructure you control, and serves
> L25: - optional answer generation through Gemini, Ollama, OpenAI-compatible, OpenAI, or Anthropic providers
> L53: |**Search modes**|Keyword (BM25), semantic (vectors), and hybrid (both rankings merged), with correction of typing 

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/Flamehaven-Filesearch 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-22", "2026-12-26"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-27 109 → 2026-12-26 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bf69e339c0c3` · [字段定义](../../DATASET.md)*
