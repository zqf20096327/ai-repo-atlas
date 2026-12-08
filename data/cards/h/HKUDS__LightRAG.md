# HKUDS/LightRAG

⭐ 41,053 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/HKUDS/LightRAG) · [官网](https://arxiv.org/abs/2410.05779) · 组织维护

**面向开发者的图结构 RAG 框架与服务端**

香港大学数据智能实验室开源的检索增强生成框架：将文档解析、文本分块、基于 LLM 的实体关系抽取构建知识图谱，并提供 local/global/hybrid 等多种查询模式与 reranker。随附 lightrag-server（REST API + 预构建 WebUI），支持 PostgreSQL/Neo4j/MongoDB/OpenSearch/Milvus 等统一存储后端，集成 RAGAS 评测与 Langfuse 追踪，经 RAG-Anything/Merge 支持经 MinerU/Docling 的多模态文档解析。安装支持 PyPI、源码（uv + bun 构建 WebUI）与 Docker Compose。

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

- 基于 LLM 抽取构建知识图谱的 RAG 索引与多种查询模式
- lightrag-server 提供 REST API 与预构建 WebUI（端口 9621）
- PostgreSQL/Neo4j/MongoDB/OpenSearch/Milvus 统一存储后端
- 集成 RAGAS 评测与 Langfuse 追踪，支持经 MinerU/Docling 的多模态解析

## 适用场景

- 为企业文档库构建带引用溯源的知识图谱问答服务
- 本地或离线部署 RAG 服务端并用 WebUI 管理与可视化知识
- 需要替换不同 LLM、嵌入与存储后端的 RAG 管道搭建

## 场景标签

`RAG` `知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: - [2026.05]🎯[New Feature]: **Merge RagAnything into LightRAG**🎉. Multimodal content parsing and extraction via **Mi
> L18: - [2025.11]🎯[New Feature]: Integrated **RAGAS for Evaluation** and **Langfuse for Tracing**. Updated the API to ret
> L121: Open `http://localhost:9621/webui` for the WebUI. The interactive REST API docs are at `http://localhost:9621/docs

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/LightRAG 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 40564 --> 41097
    line [40608, 40641, 40661, 40673, 40687, 40693, 40708, 40722, 40746, 40761, 40777, 40792, 40805, 40815, 40836, 40867, 40891, 40909, 40923, 40941, 40967, 40993, 41012, 41029, 41039, 41053, 41053]
```

2026-11-08 40,608 → 2026-12-08 41,053（+445）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e1d61b3bbce9` · [字段定义](../../DATASET.md)*
