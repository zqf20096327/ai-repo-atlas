# 01aptx01/ThaiLegalRAG-Embedding-NLPLab

⭐ 3 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/01aptx01/ThaiLegalRAG-Embedding-NLPLab) · 个人维护

**泰国法律条文 RAG 检索实验项目：对比四种检索方法并核验引用**

面向泰国法律条文检索的实验项目，在同一语料库上对比 Binary BoW、TF-IDF、Word2Vec、BGE-M3 四种检索方法，按条文分块建立索引，可接入 Typhoon API 生成泰语回答并在展示前核验引用与证据一致性。附带的 Web 界面提供 Playground、Compare、Evaluate、History 页面，仓库内保存了 3,729 个 CCL 测试问题的检索评测结果。默认示例在 CPU 上以仅检索模式运行；索引 joblib 文件加载时可能执行代码，文档提示只加载可信索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对比四种检索方法（BoW/TF-IDF/Word2Vec/BGE-M3），附 Recall@5、nDCG@5 等指标结果
- 3,729 个 CCL 测试问题 × 5,127 条条文的检索评测结果存于仓库
- 生成回答前核验引用与证据一致性，提供 Trace 与 token 用量查看
- Web 界面与 API，支持仅检索模式与可选生成模式

## 适用场景

- 查找并浏览泰国法律条文，查看检索到的原文出处
- 对比不同检索方法在同一法律语料上的表现
- 在启用 API key 后获得带引用核验的泰语法律问答

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L8: Thai Legal RAG เป็นโปรเจกต์ทดลองค้นตัวบทกฎหมายไทยและเปรียบเทียบ Retriever สี่วิธีบนคลังเดียวกัน ระบบจัดอันดับมาตรา แ
> L57: ผลชุดนี้ใช้คำถาม NitiBench CCL Test ครบ **3,729 ข้อ** กับคลังตัวบท CCL (Corporate and Commercial Law หรือกฎหมายบริษ

## 星数曲线

```mermaid
xychart-beta
    title "01aptx01/ThaiLegalRAG-Embedding-NLPLab 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1214848042a2` · [字段定义](../../DATASET.md)*
