# salikhussain71-code/PAKGOV-RAG-project

⭐ 137 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/salikhussain71-code/PAKGOV-RAG-project) · 个人维护

**乌尔都-英双语 RAG 研究项目：问答巴基斯坦法律文件并给出引用**

面向巴基斯坦宪法与参议院文件的研究型 RAG 系统：PDF 抽取（PyMuPDF/pdfplumber）、分块、多语言 MiniLM 嵌入、BM25 与 FAISS 稠密检索经 RRF 融合，答案为抽取式且必须附来源引用，证据不足时返回 insufficient evidence 而非猜测。项目在固定 50 题评测集上对比三种检索器并公开失败案例（13 条 R@5 未命中的分析），提供 Streamlit 演示与一条命令复现结果表。语料为 6,711 个分块，扩展部分含 10 份参议院 PDF，其中 2 份扫描件 OCR 尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 + FAISS 稠密检索经 Reciprocal Rank Fusion (k=60) 融合
- 抽取式回答并附 [Source: ...] 引用，证据不足时拒绝作答
- 50 题评测集（英/乌/混合）对比三种检索器并公开失败分析
- 乌尔都文本 Unicode NFC 归一化与跨语言相似度检查

## 适用场景

- 用英语或乌尔都语查询巴基斯坦宪法条款并获得带出处的答案
- 研究低资源语言（乌尔都语）检索质量并进行复现实验
- 参考其混合检索 + 引用溯源 + 失败记录的 RAG 评测方法

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L82: PAKGOV-RAG answers questions about the **Constitution of Pakistan** in **English, Urdu, or a mix of both**.
> L84: 1. It **retrieves** the most relevant passages (BM25 + dense, fused with Reciprocal Rank Fusion).
> L89: It is also a small, honest study of retrieval quality on a **low-resource language**. Three retrievers are compared

## 星数曲线

```mermaid
xychart-beta
    title "salikhussain71-code/PAKGOV-RAG-project 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-05"]
    y-axis "stars" 128 --> 138
    line [129, 130, 131, 132, 134, 136, 137, 137]
```

2026-11-02 129 → 2026-12-05 137（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2e315c4094ea` · [字段定义](../../DATASET.md)*
