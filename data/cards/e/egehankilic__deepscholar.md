# egehankilic/deepscholar

⭐ 20 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/egehankilic/deepscholar) · [官网](https://www.egehankilic.com/) · 个人维护

**面向研究者的本地 RAG 问答工具：答案逐句附引文并删去无出处句子**

基于 FastAPI、Next.js 与 pgvector 的自托管研究论文问答系统。上传 PDF 后自动抽取标题、作者、方法、数据集等元数据，采用向量+关键词混合检索（RRF 融合）加 BM25 重排序生成带 [N] 标记的答案，后处理删除无引文的事实句并重建引文列表。内置检索精度、引文正确性、答案忠实度三项启发式评分与知识图谱、论文对比页面。默认配合 Ollama 完全本地运行（无需 API key），也可切换 OpenAI 或任意兼容服务。限制包括不支持扫描版 PDF、无鉴权、7B 以下模型引文遵循度低。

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

- 答案逐句附 [N] 引文，后处理剥离无出处事实句并从标记重建引文列表
- 混合检索：向量+关键词 RRF 融合 + Okapi BM25 重排序（0.6/0.4 加权）
- 元数据抽取、知识图谱与论文并排对比
- 检索精度/引文正确性/答案忠实度三项自评指标与日志

## 适用场景

- 对自己上传的一批研究论文进行可核验的问答
- 对比多篇论文的方法、数据集与指标
- 本地运行避免 PDF 上传到外部服务
- 通过分析面板观察检索质量随时间的变化

## 场景标签

`RAG` `文档问答` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: Ask questions about a pile of research papers and get answers you can actually check. Answers are built from number
> L93: 1. **Hybrid search.** Vector search misses exact names (a dataset, a metric); keyword search misses paraphrases. Bo
> L13: Runs fully local with Ollama (no API key, your PDFs never leave your machine), or with OpenAI if you prefer.

## 星数曲线

```mermaid
xychart-beta
    title "egehankilic/deepscholar 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-28 19 → 2026-12-26 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `38f4af6f2e86` · [字段定义](../../DATASET.md)*
