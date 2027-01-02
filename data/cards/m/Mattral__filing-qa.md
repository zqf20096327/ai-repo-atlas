# Mattral/filing-qa

⭐ 127 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Mattral/filing-qa) · 个人维护

**财报文档多模态问答系统：带数字溯源与引用的回答**

面向财报文档的检索增强问答原型：摄入 PDF 文本与表格（图表描述经视觉 LLM 索引），检索层用稠密向量加 BM25 经 RRF 融合，生成层配数字落地校验、PII 脱敏与沙盒计算器，回答带引用。在 119 题黄金集上给出检索与回答指标，但部分链路（图表抽取、重排、护栏全流程）未评估，且从未真实部署。提供本地免费模式与 Docker 服务器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索：dense+BM25 经 RRF 融合，可配知识图谱
- 数字落地护栏：标记答案中上下文不含的数字
- 图表经视觉 LLM 描述后随文本一起索引
- 各层组件可插拔，改一行配置切换 provider

## 适用场景

- 对上市公司财报提问并要求带出处的数字回答
- 验证 RAG 检索与数字落地指标的可复现评测
- 本地免费模型跑通财报问答流程

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: > **A research prototype for question answering over financial filings.** Multimodal RAG with
> L59: |Exact figures like `$23.35B` or `TSLA` miss semantic search|Hybrid RRF: dense embeddings + BM25 keyword fused with

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/filing-qa 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 90 --> 130
    line [93, 98, 99, 104, 109, 111, 114, 118, 119, 123, 126, 127, 127]
```

2026-12-04 93 → 2027-01-02 127（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `95beeb7e55cb` · [字段定义](../../DATASET.md)*
