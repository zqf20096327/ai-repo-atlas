# HKUDS/LightRAG

⭐ 41,192 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/HKUDS/LightRAG) · [官网](https://arxiv.org/abs/2410.05779) · 组织维护 · 中文 README

**面向开发者的图结构 RAG 框架：文档入、查询出**

来自 HKUDS 的检索增强生成框架，将文档解析为知识图谱并支持多种查询模式（含重排序、引用溯源、上下文返回）。提供 API 服务器与 WebUI，支持 PostgreSQL/Neo4j/MongoDB/OpenSearch 等多种存储后端，可通过 RAG-Anything/MinerU/Docling 处理多模态文档，集成 RAGAS 评估与 Langfuse 追踪。安装方式包括 PyPI、源码（uv + bun 构建 WebUI）与 Docker Compose；服务器默认绑定 0.0.0.0 且认证关闭，需按提示配置 API key 或绑定私有地址。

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

- 基于知识图谱的索引与检索流程，支持 Fix/Recursive/Vector/Paragraph 等分块策略
- WebUI 与 REST API，支持文档插入、查询与图谱可视化
- 多种存储后端与四角色（EXTRACT/QUERY/KEYWORDS/VLM）独立 LLM 配置
- Ollama 兼容 API 路由与 RAGAS 评估、Langfuse 追踪集成

## 适用场景

- 为文档库搭建带知识图谱的检索增强问答服务
- 接入多模态文档（PDF/Office/表格/公式）做 RAG
- 需要引用溯源与检索上下文的 RAG 系统评估

## 场景标签

`RAG` `知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: # 🚀 LightRAG: Simple and Fast Retrieval-Augmented Generation
> L18: - [2025.11]🎯[New Feature]: Integrated **RAGAS for Evaluation** and **Langfuse for Tracing**. Updated the API to ret
> L43: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/LightRAG 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 40702 --> 41236
    line [40746, 40761, 40777, 40792, 40805, 40815, 40836, 40867, 40891, 40909, 40923, 40941, 40967, 40993, 41012, 41029, 41039, 41053, 41062, 41094, 41109, 41124, 41146, 41165, 41180, 41192]
```

2026-11-18 40,746 → 2026-12-17 41,192（+446）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f7dabc08adfa` · [字段定义](../../DATASET.md)*
