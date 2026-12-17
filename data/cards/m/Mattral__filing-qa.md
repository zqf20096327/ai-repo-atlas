# Mattral/filing-qa

⭐ 109 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Mattral/filing-qa) · 个人维护

**财报问答的多模态 RAG 研究原型，带数值校验与引用**

面向公开财报文档的问答研究原型：摄取管线将 PDF 文本、表格与图表图像索引（视觉 LLM 描述图表），查询管线采用 dense 嵌入与 BM25 的 RRF 混合检索、数值 grounding 护栏与沙箱计算器，回答附来源引用。提供 REST API（FastAPI）与 CLI，多租户分区、SLO 告警与 OpenTelemetry 可观测配置。作者以三层标签标注各功能的实现/评估/部署状态，并在 119 题黄金集上公开测量结果，声明未作为真实部署运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索：dense 嵌入 + BM25 经 RRF 融合，黄金集 evidence hit@5 0.71
- 数值 grounding 护栏：标记回答中上下文不存在的数字，附受限解释器计算器
- 各模型层（生成/视觉/嵌入/向量库）可插拔，改一条 .env 即切换 provider
- 摄取前 PII 脱敏（Presidio + CUSIP/ISIN 正则），并提供 119 题黄金集评测脚本

## 适用场景

- 对 10-K 等财报文档做带引用来源的事实问答
- 需要验证回答中数字是否有出处的金融文档检索
- 作为多 provider 可切换 RAG 架构的参考实现与评测基准

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: > **A research prototype for question answering over financial filings.** Multimodal RAG with
> L59: |Exact figures like `$23.35B` or `TSLA` miss semantic search|Hybrid RRF: dense embeddings + BM25 keyword fused with
> L109: *Every model-facing layer (text generation, vision, embeddings, vector store) is independently pluggable. Switch v

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/filing-qa 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 90 --> 110
    line [91, 92, 93, 98, 99, 104, 109, 109]
```

2026-11-18 91 → 2026-12-17 109（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `912fb6d4b160` · [字段定义](../../DATASET.md)*
