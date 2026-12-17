# CemTitor/turkish-legal-rag-eval

⭐ 3 · Python · 推送 2026-12-15 · [GitHub](https://github.com/CemTitor/turkish-legal-rag-eval) · [官网](https://turkish-legal-rag.streamlit.app) · 个人维护

**土耳其法律条文 RAG 问答与检索评测基础设施**

覆盖 4 部土耳其法律（KVKK、657、4734、4982）的引用溯源 RAG：按条文分块，支持 dense（bge-m3+Qdrant）、BM25、RRF 混合及 cross-encoder 重排四种检索方式，答案带 [K1] 引用标签并由代码校验，无证据时拒答。配套 eval 基础设施：100 题外部来源 golden set，按类别报告 Recall@k/MRR、拒答与编造检测。提供 FastAPI、TypeScript MCP server + agent、只读 SQL 工具与 Streamlit 界面，全本地运行（Ollama、Qdrant）。需自备法条 PDF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索四种方式并排评测（dense/BM25/RRF hybrid/reranker）
- 引用标签代码级校验与拒答行为测量（搜索漏/模型漏分开统计）
- 100 题外部来源 golden set，按类别与来源拆分 Recall@k、MRR
- FastAPI + MCP server + agent + 只读 SQL 工具四层防护

## 适用场景

- 对土耳其法律条文做带出处的问答查询
- 用同一题集量化对比不同检索/提示词/模型配置的效果
- 搭建法律领域本地化 RAG 与评测流水线时参考其方法

## 场景标签

`RAG` `模型评测` `文档问答` · 领域:评测与运维

## 证据(README 行号)

> L3: **Türk mevzuatı üzerinde hibrit aramalı, kaynak gösteren RAG asistanı ve onu ölçen eval altyapısı.**
> L5: - **RAG:** 4 kanun (KVKK, 657, 4734, 4982), madde bazlı parçalama, dense (bge-m3) + BM25 + RRF hibrit arama, cross-e
> L7: - **Servis:** FastAPI (`/ask`, `/search`, `/metrics`), TypeScript MCP sunucusu + agent, salt-okunur SQL aracı, Strea

## 星数曲线

```mermaid
xychart-beta
    title "CemTitor/turkish-legal-rag-eval 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `e2da4199e4fc` · [字段定义](../../DATASET.md)*
