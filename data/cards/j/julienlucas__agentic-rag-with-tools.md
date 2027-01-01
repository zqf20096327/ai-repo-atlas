# julienlucas/agentic-rag-with-tools

⭐ 20 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/julienlucas/agentic-rag-with-tools) · [官网](https://agentic-rag-search.vercel.app) · 个人维护

**面向金融财报问答的多智能体 RAG 系统（附评测）**

基于 Django 的多智能体 RAG 应用：混合检索（BM25 稀疏向量 + 稠密向量，Qdrant 中经 RRF 融合，Cohere 重排）、按文档路由，回答模型带 search/grep/read_page/open_doc/navigate 五个文件系统式工具，最多 5 轮检索并生成带 [n] 引用、可点击定位到 PDF 页面的回答。作者在 FinanceBench（84 份 SEC 报告、12000 页）上评测并给出正确率与每问成本数字。面向需要自建带引用溯源问答系统的开发者；需配置 AWS Bedrock 或 Anthropic/Cohere API、Qdrant、Mistral OCR 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五工具导航（search/grep/read_page/open_doc/navigate），作者报告带工具提升约 29 个百分点
- 混合检索：BM25 + 稠密向量在 Qdrant 中 RRF 融合，Cohere 重排 + 父子分块 + 多查询
- 强制引用生成：每条论断附 [n] 引用，前端点击定位到 OCR 页面
- 多用户租户隔离（Qdrant tenant_id），文档持久化避免重复 OCR/embedding

## 适用场景

- 对多份长财报文档构建带引用溯源的问答系统
- 按租户隔离地索引和检索用户各自的文档
- 在 FinanceBench 类数据集上复现和对比 RAG 评测结果

## 场景标签

`RAG` `多智能体` `模型评测` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L6: Ce système RAG combine un récupérateur hybride (BM25 + embeddings dans Qdrant, reranking Cohere), un routage
> L30: Le modèle de génération reçoit les 10 meilleurs passages et les cinq outils décrits plus bas. Il répond directement
> L55: ## Stack de modèles

## 星数曲线

```mermaid
xychart-beta
    title "julienlucas/agentic-rag-with-tools 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-02 19 → 2027-01-01 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cbad06e5f032` · [字段定义](../../DATASET.md)*
