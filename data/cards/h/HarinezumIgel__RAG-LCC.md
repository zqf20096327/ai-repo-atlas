# HarinezumIgel/RAG-LCC

⭐ 38 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HarinezumIgel/RAG-LCC) · [官网](https://harinezumigel.github.io/RAG-LCC/) · 个人维护

**本地 RAG 实验场：调试检索质量、置信度与过滤链**

面向研究者与工程师的本地 RAG 实验环境，围绕四个应用组成流水线：DocClassify（LLM 关键词提取与批量分类、语义压缩）、RAGLoad（文档抽取与四路并行索引：ChromaDB 稠密向量、BM25、实体共现图、正则词性索引）、RAGChat/RAGChatService（多轮对话与 Open WebUI 集成）。每轮可输出启发式置信度分解（C_heuristic、C_top_score 等六项），几乎全部参数为配置项而非代码改动；项目自述为实验性洞察工具而非生产 RAG。状态为 Experimental。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四路并行索引：稠密向量、BM25、实体共现图、正则词性索引
- 每轮输出六项启发式置信度指标与 LLM judge 动态评分
- 七种分块策略与可配置编排流、检索策略、合规过滤链
- 支持 Open WebUI 集成与 DuckDuckGo 网络检索支路

## 适用场景

- 在小型测试语料上对比不同检索配置找出 RAG 失败原因
- 在有限显存/普通硬件上运行多语言文档 RAG 实验
- 通过 Open WebUI 使用带来源标注的本地问答
- 学习 RAG 内部机制的教学实验

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L57: **RAG‑LCC is an experimental Retrieval‑Augmented Generation (RAG) lab focused on understanding and controlling retr
> L73: Short: If you want to understand *why* your RAG fails, RAG-LCC gives you a playground to experiment with the parame
> L152: - **ChromaDB** — dense embedding vectors (Snowflake Arctic Embed L v2.0) for semantic search

## 星数曲线

```mermaid
xychart-beta
    title "HarinezumIgel/RAG-LCC 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-13", "2026-12-26"]
    y-axis "stars" 34 --> 39
    line [35, 37, 38, 38]
```

2026-11-27 35 → 2026-12-26 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e137f1bcbb8c` · [字段定义](../../DATASET.md)*
