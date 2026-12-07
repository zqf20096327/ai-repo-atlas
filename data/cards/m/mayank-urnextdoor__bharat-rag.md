# mayank-urnextdoor/bharat-rag

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/mayank-urnextdoor/bharat-rag) · 个人维护

**面向印度政务文档的印地/英语/Hinglish RAG 问答工具**

针对印度政府计划指南、通知和 FAQ 的检索增强生成流水线：支持 PDF/TXT/Markdown 摄入、天城文感知分句与混合脚本 BM25 分词，可选多语言稠密向量经 RRF 融合，回答由 Claude 生成并带 [source:page] 引用校验。检索完全离线，生成答案需 Anthropic API key；无 key 时退化为仅检索模式。提供 CLI（ingest/ask/eval/serve）与 FastAPI /ask 端点，附 30 题评测集与 hit@k/MRR 指标。当前状态 alpha（0.1.0），未上架 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合脚本 BM25 分词器：天城文+拉丁、印地/英/Hinglish 停用词与轻量后缀还原
- RRF 融合的可选稠密检索；仅 BM25 即可完全离线运行
- 双语文词典扩展罗马化印地语查询（kisan→किसान→ration 类映射）
- 30 题三语言评测集，按语言报告 hit@k 与 MRR

## 适用场景

- 用印地语或 Hinglish 查询仅以英语发布的政府计划文档
- 为 Devanagari 文档建立带来源页码引用的问答索引
- 作为可读的多语言 RAG 参考实现运行评测与回归检查

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: bharat-rag is a small, readable retrieval-augmented generation (RAG) pipeline for
> L50: - **Grounded answers** with Claude: answer only from retrieved excerpts, cite
> L53: - **CLI** (`ingest`, `ask`, `eval`, `serve`) and a minimal **FastAPI** `/ask` endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "mayank-urnextdoor/bharat-rag 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `ac8528692ff6` · [字段定义](../../DATASET.md)*
