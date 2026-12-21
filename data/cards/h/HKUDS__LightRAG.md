# HKUDS/LightRAG

⭐ 41,243 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/HKUDS/LightRAG) · [官网](https://arxiv.org/abs/2410.05779) · 组织维护 · 中文 README

**给开发者的图结构 RAG 框架：知识图谱+向量检索的问答服务**

HKUDS 出品的检索增强生成框架，将文档解析后抽取实体构建知识图谱，结合向量检索提供 naive/local/global/hybrid 等查询模式，并附带 lightrag-server（REST API + WebUI）。支持 PostgreSQL/Neo4j/MongoDB/OpenSearch 等统一存储后端、重排序、引用溯源、RAGAS 评测与 Langfuse 追踪，经 RAG-Anything 合并支持 MinerU/Docling 多模态解析。安装方式覆盖 PyPI、源码（uv 管理）与 Docker Compose；默认绑定 0.0.0.0 且认证关闭，README 提示需配置 API key 或绑定私有地址。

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

- 知识图谱抽取与多种查询模式，支持引用溯源
- 多存储后端：PostgreSQL/Neo4j/MongoDB/OpenSearch 统一方案
- RAGAS 评测与 Langfuse 追踪集成，API 返回检索上下文
- 交互式 setup wizard 与 Docker 部署（含离线部署指引）

## 适用场景

- 为自有文档库搭建带知识图谱的检索问答服务
- 处理 PDF/Office/表格等多模态文档的 RAG 管道
- 对 RAG 系统做检索质量评测与链路追踪

## 场景标签

`RAG` `知识图谱` `文档解析` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: # 🚀 LightRAG: Simple and Fast Retrieval-Augmented Generation
> L31: - [2024.11]🎯[New Feature] Introducing the LightRAG WebUI — an interface that allows you to insert, query, and visua
> L18: - [2025.11]🎯[New Feature]: Integrated **RAGAS for Evaluation** and **Langfuse for Tracing**. Updated the API to ret

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/LightRAG 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 40762 --> 41286
    line [40805, 40815, 40836, 40867, 40891, 40909, 40923, 40941, 40967, 40993, 41012, 41029, 41039, 41053, 41062, 41094, 41109, 41124, 41146, 41165, 41180, 41192, 41218, 41223, 41233, 41243]
```

2026-11-22 40,805 → 2026-12-21 41,243（+438）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1dd6ad1ae009` · [字段定义](../../DATASET.md)*
