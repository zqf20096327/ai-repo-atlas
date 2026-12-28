# egehankilic/deepscholar

⭐ 20 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/egehankilic/deepscholar) · [官网](https://www.egehankilic.com/) · 个人维护

**面向研究者的本地 RAG 论文问答，答案带可核验引用**

FastAPI + Next.js + pgvector 构建的单机研究论文问答系统：上传 PDF 后经 PyMuPDF 抽取文本、分块、嵌入入库，并抽取标题、方法、数据集、指标等结构化元数据。检索采用向量+关键词混合召回、RRF 融合、BM25 重排序；生成阶段强制每条事实句携带 [N] 引用标记，后处理剥离未引用句子并重建引用列表。默认经 Ollama 全本地运行无需 API key，也可切换 OpenAI 或其他 OpenAI 兼容后端；仅支持单用户、无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 答案强制带 [N] 引用标记，未引用句子在后处理中被剥离
- 混合检索：向量+关键词 RRF 融合后做 Okapi BM25 重排序
- 知识图谱节点含 papers/methods/datasets/tasks 及类型化边
- 每问记录检索精度并输出分析页

## 适用场景

- 对一批论文提问并获得可逐句核验来源的回答
- 多篇论文的方法/数据集/指标横向对比
- 浏览论文间 uses/evaluates_on 等知识图谱关系

## 场景标签

`RAG` `文档问答` `知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L11: Ask questions about a pile of research papers and get answers you can actually check. Answers are built from number
> L13: Runs fully local with Ollama (no API key, your PDFs never leave your machine), or with OpenAI if you prefer.
> L85: 1. **Hybrid search.** Vector search misses exact names (a dataset, a metric); keyword search misses paraphrases. Bo

## 星数曲线

```mermaid
xychart-beta
    title "egehankilic/deepscholar 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-28"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-29 19 → 2026-12-28 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3a9217e68b1b` · [字段定义](../../DATASET.md)*
