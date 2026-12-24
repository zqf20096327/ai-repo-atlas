# HarinezumIgel/RAG-LCC

⭐ 38 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/HarinezumIgel/RAG-LCC) · [官网](https://harinezumigel.github.io/RAG-LCC/) · 个人维护

**本地 RAG 实验实验室：定位检索与上下文组装失败原因**

定位为实验性 RAG 研究工作台（MIT 许可，状态 Experimental），围绕四个应用组成流水线：DocClassify 用 LLM 关键词抽取做文档预分类并输出可 SQL 过滤的 CSV；RAGLoad 构建 ChromDB 向量、BM25、实体共现图与正则词性四路并行索引，含合规过滤链与 7 种分块策略；RAGChat/RAGChatService 提供多轮对话与 Open WebUI 集成。每轮输出置信度分解（C_final、C_coverage 等，由 LLM judge 与静态分数动态确定，不与金标答案对比）。面向研究者、工程师与学习者，作者声明它是洞察工具而非日常生产 RAG。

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

- 每轮输出置信度分解指标，量化评估检索质量
- 四路并行索引：向量、BM25、实体共现图、正则词性
- 十阶段检索流水线：问题拆分、查询改写、混合检索、重排与上下文组装
- DocClassify 支持 SQL 过滤决定哪些文档进入索引

## 适用场景

- 调试多轮对话中代词漂移导致的 RAG 失败
- 在小语料上对比不同检索策略与分块参数
- 用置信度指标替代直觉评估检索改动效果
- 在受限硬件上运行本地 RAG 实验

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L57: **RAG‑LCC is an experimental Retrieval‑Augmented Generation (RAG) lab focused on understanding and controlling retr
> L73: Short: If you want to understand *why* your RAG fails, RAG-LCC gives you a playground to experiment with the parame
> L81: The system is built around four applications that form a deliberate pipeline:

## 星数曲线

```mermaid
xychart-beta
    title "HarinezumIgel/RAG-LCC 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-13", "2026-12-24"]
    y-axis "stars" 34 --> 39
    line [35, 37, 38, 38]
```

2026-11-25 35 → 2026-12-24 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `141e5a2bc67b` · [字段定义](../../DATASET.md)*
