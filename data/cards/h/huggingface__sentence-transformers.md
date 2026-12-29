# huggingface/sentence-transformers

⭐ 19,436 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/huggingface/sentence-transformers) · [官网](https://www.sbert.net) · 组织维护

**为开发者提供句向量嵌入、检索与重排序的计算和训练框架**

Python 框架，提供四类模型的统一接口：Sentence Transformer 嵌入、Cross-Encoder 重排序、Sparse Encoder 稀疏嵌入、Multi-Vector（ColBERT 式）late-interaction 检索。可直接加载 Hugging Face 上 15,000+ 预训练模型计算嵌入与相似度分数，也支持用 20+ 种损失函数微调自有模型，覆盖 100+ 语言。需 Python 3.10+、PyTorch 2.2+、transformers v5.0+，通过 pip 安装；训练环节另提供 AI coding agent 技能包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 16,331 位贡献者
- 涨星:近 1 天 **+6**(自 20261016 起算)
- 安装:pypi 包 `sentence-transformers` 月下载 22,332,616

## 能力要点

- 四类模型统一 API：嵌入、重排序、稀疏编码、多向量 late-interaction
- Hugging Face 上 15,000+ 预训练模型可直接加载
- 20+ 嵌入损失函数与训练中评估，支持微调自有模型
- extras 支持 image/audio/video 模态及 ONNX、OpenVINO 导出

## 适用场景

- 为语义搜索或 RAG 管线计算文本嵌入与相似度
- 在检索管线第二阶段用 Cross-Encoder 重排序候选段落
- 在自己的语料上微调任务专用的嵌入/重排序模型
- 做聚类、释义挖掘等多语言文本分析

## 场景标签

`RAG` `语义搜索` `微调` · 领域:知识与检索

## 证据(README 行号)

> L9: This framework provides an easy method to compute embeddings for accessing, using, and training state-of-the-art emb
> L38: model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
> L68: model = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2")

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/sentence-transformers 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 19303 --> 19448
    line [19315, 19321, 19325, 19333, 19335, 19339, 19345, 19349, 19364, 19368, 19369, 19373, 19376, 19385, 19388, 19398, 19400, 19406, 19413, 19415, 19419, 19422, 19423, 19427, 19430, 19436, 19436]
```

2026-11-30 19,315 → 2026-12-29 19,436（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `17f5cd200ff6` · [字段定义](../../DATASET.md)*
