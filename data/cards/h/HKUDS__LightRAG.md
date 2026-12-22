# HKUDS/LightRAG

⭐ 41,253 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/HKUDS/LightRAG) · [官网](https://arxiv.org/abs/2410.05779) · 组织维护 · 中文 README

**给开发者用的图结构 RAG 框架与服务**

HKUDS 团队开发的检索增强生成框架，将文档抽取为知识图谱并支持多模式检索查询，配套提供 REST API 服务器与 WebUI。支持多种存储后端（PostgreSQL、Neo4j、MongoDB、OpenSearch 及本地文件）、文本分块策略可选、角色化 LLM 配置、重排序、引用溯源与多模态解析（经 MinerU/Docling）。可通过 PyPI、源码或 Docker Compose 部署，默认需配置 LLM 与 embedding 的 API key。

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

- 知识图谱索引与检索流程，支持重排序查询模式
- 四种存储角色可独立配置不同 LLM（EXTRACT/QUERY/KEYWORDS/VLM）
- 内置 API 服务器与 WebUI，PyPI 包预编译前端
- 集成 RAGAS 评估与 Langfuse 追踪

## 适用场景

- 把一批文档建成知识图谱做问答检索
- 私有化部署一个带 WebUI 的 RAG 服务
- 对 RAG 管道做检索精度评估与链路追踪

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: # 🚀 LightRAG: Simple and Fast Retrieval-Augmented Generation
> L31: - [2024.11]🎯[New Feature] Introducing the LightRAG WebUI — an interface that allows you to insert, query, and visua
> L121: Open `http://localhost:9621/webui` for the WebUI. The interactive REST API docs are at `http://localhost:9621/docs

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/LightRAG 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 40772 --> 41296
    line [40815, 40836, 40867, 40891, 40909, 40923, 40941, 40967, 40993, 41012, 41029, 41039, 41053, 41062, 41094, 41109, 41124, 41146, 41165, 41180, 41192, 41218, 41223, 41233, 41243, 41253]
```

2026-11-23 40,815 → 2026-12-22 41,253（+438）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1c354cf2cd55` · [字段定义](../../DATASET.md)*
