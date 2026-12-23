# HKUDS/LightRAG

⭐ 41,278 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HKUDS/LightRAG) · [官网](https://arxiv.org/abs/2410.05779) · 组织维护 · 中文 README

**给开发者的图结构 RAG 框架：知识图谱检索增强生成**

港大 HKUDS 开源的检索增强生成框架：文档索引阶段用 LLM 抽取实体关系构建知识图谱，查询阶段提供 naive/local/global/hybrid 等模式与 reranker，输出带引用溯源。提供 API 服务器与 WebUI（插入、查询、图谱可视化），支持 PostgreSQL/Neo4j/MongoDB/OpenSearch 等存储后端，经 RAG-Anything/MineU 集成多模态文档解析，集成 RAGAS 评估与 Langfuse 追踪。面向需要自建 RAG 系统的开发者，默认需配置 OpenAI 类 LLM 与嵌入 API key。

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

- 基于知识图谱的索引与检索流程，查询结果返回引用与检索上下文
- 支持 PostgreSQL/Neo4j/MongoDB/OpenSearch 等统一存储后端
- 集成 RAGAS 评估与 Langfuse 追踪，API 返回检索上下文
- WebUI 支持文档插入、查询与知识图谱可视化

## 适用场景

- 为团队文档库搭建可溯源的知识图谱问答系统
- 接入本地或云端 LLM 构建 RAG 服务
- 处理 PDF/Office 等多模态文档的检索增强生成

## 场景标签

`RAG` `知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: # 🚀 LightRAG: Simple and Fast Retrieval-Augmented Generation
> L21: - [2025.08]🎯[New Feature] **Reranker** is now supported, significantly boosting performance for mixed queries (set 
> L31: - [2024.11]🎯[New Feature] Introducing the LightRAG WebUI — an interface that allows you to insert, query, and visua

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/LightRAG 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 40769 --> 41324
    line [40815, 40836, 40867, 40891, 40909, 40923, 40941, 40967, 40993, 41012, 41029, 41039, 41053, 41062, 41094, 41109, 41124, 41146, 41165, 41180, 41192, 41218, 41223, 41233, 41243, 41253, 41278]
```

2026-11-24 40,815 → 2026-12-23 41,278（+463）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `34797f166a64` · [字段定义](../../DATASET.md)*
