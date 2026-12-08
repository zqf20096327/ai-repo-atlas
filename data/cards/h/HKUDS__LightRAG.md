# HKUDS/LightRAG

⭐ 41,062 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/HKUDS/LightRAG) · [官网](https://arxiv.org/abs/2410.05779) · 组织维护 · 中文 README

**图结构 RAG 框架：为文档问答提供检索增强生成服务**

HKUDS 出品的检索增强生成框架，将文档解析为知识图谱并支持实体关系抽取，提供本地/API/多模态文档解析、多种文本分块策略、四种角色专属 LLM 配置与重排序查询模式。存储后端涵盖 PostgreSQL、Neo4j、MongoDB、OpenSearch 等，集成 RAGAS 评估与 Langfuse 追踪，附带 WebUI 与 Ollama 兼容 API。可通过 uv/pip、源码或 Docker 部署；默认绑定 0.0.0.0 且鉴权关闭，需按文档配置密钥。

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

- 基于知识图谱的索引与检索流程，支持重排序查询模式
- RAG-Anything 集成实现 PDF/图像/Office/表格/公式多模态解析
- 多存储后端统一支持（PostgreSQL/Neo4j/MongoDB/OpenSearch）
- WebUI 可视化插入、查询与展示知识

## 适用场景

- 为自有文档库搭建知识图谱问答服务
- 对企业文档做带引用溯源的检索增强问答
- 使用 Docker 快速部署含嵌入/重排/存储的本地 RAG 服务
- 评估与追踪 RAG 检索质量（RAGAS/Langfuse）

## 场景标签

`RAG` `知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: # 🚀 LightRAG: Simple and Fast Retrieval-Augmented Generation
> L31: - [2024.11]🎯[New Feature] Introducing the LightRAG WebUI — an interface that allows you to insert, query, and visua
> L161: Using another provider? Also set `LLM_BINDING_HOST` and `LLM_MODEL` (keep `LLM_BINDING=openai` for any OpenAI-comp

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `53b7d40a79bd` · [字段定义](../../DATASET.md)*
