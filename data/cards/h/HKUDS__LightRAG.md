# HKUDS/LightRAG

⭐ 41,165 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/HKUDS/LightRAG) · [官网](https://arxiv.org/abs/2410.05779) · 组织维护 · 中文 README

**面向开发者的图谱增强 RAG 框架与服务器**

HKUDS 出品的检索增强生成框架：将文档解析、切块（Fix/Recursive/Vector/Paragraph 等策略）、知识图谱抽取与检索查询整合为可部署服务，提供 REST API、内置 WebUI 与 Ollama 兼容路由，支持 PostgreSQL、Neo4j、MongoDB、OpenSearch 等存储后端及 reranker、引用溯源、RAGAS 评测与 Langfuse 追踪。经 PyPI/源码/Docker 安装，默认配置需提供 OpenAI 兼容 API key；lightrag-server 默认绑定 0.0.0.0 且认证关闭，需自行加固。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.6 天,年发版 28,315 位贡献者
- 涨星:近 1 天 **+21**(自 20261016 起算)
- 安装:pypi 包 `cairosvg` 月下载 13,091,552
- 平台:— · 协议:OPENAI-API / OLLAMA

## 能力要点

- 知识图谱抽取与检索查询，支持四种角色化 LLM 配置（EXTRACT/QUERY/KEYWORDS/VLM）
- 多存储后端：PostgreSQL/Neo4j/MongoDB/OpenSearch 等统一接入
- 通过 MinerU/Docling 服务做多模态内容解析（RAG-Anything 合并）
- 内置 WebUI 与 REST API，兼容 Ollama 客户端路由

## 适用场景

- 为自有文档库搭建可查询的知识图谱 RAG 服务
- 对 PDF/Office/表格等文档做多模态解析后检索问答
- 用 RAGAS 对 RAG 管线的上下文精度做评测

## 场景标签

`RAG` `知识图谱` `文档解析` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: # 🚀 LightRAG: Simple and Fast Retrieval-Augmented Generation
> L121: Open `http://localhost:9621/webui` for the WebUI. The interactive REST API docs are at `http://localhost:9621/docs
> L161: Using another provider? Also set `LLM_BINDING_HOST` and `LLM_MODEL` (keep `LLM_BINDING=openai` for any OpenAI-comp

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/LightRAG 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 40678 --> 41209
    line [40722, 40746, 40761, 40777, 40792, 40805, 40815, 40836, 40867, 40891, 40909, 40923, 40941, 40967, 40993, 41012, 41029, 41039, 41053, 41062, 41094, 41109, 41124, 41146, 41165]
```

2026-11-16 40,722 → 2026-12-15 41,165（+443）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `0c9a39a262be` · [字段定义](../../DATASET.md)*
