# erendikmenn/jev-rag-benchmark

⭐ 21 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/erendikmenn/jev-rag-benchmark) · 个人维护

**土耳其语 RAG 重排序基准：可复现对比重排序质量、成本**

一个土耳其语短答案 RAG 实验基准，回答两个问题：重排序是否改善段落选择，以及四个答案生成模型在相同检索证据上的表现。候选池采用冻结的 BM25+BGE-M3 混合检索 top-20，所有重排序器（Jev、Cohere、Clef Flash、Luna Decisions）接收相同候选文本与顺序，生成模型共享同一上下文与提示词哈希。原始响应、排名、协议与成本全部提交到 results/ 目录，提供离线重算脚本；项目设成本上限并记录全部失败调用。明确声明这是小语料短答案基准，不构成通用 RAG 排行榜。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结候选池与提示词哈希保证可复现，语料 SHA-256 校验一致
- 同时测量 Recall@5、nDCG@5、MRR@5 与重排序成本
- 提供离线重算脚本，无需 API 调用即可复现结果
- 包含批量/逐段打分两种策略及逐案例失败诊断

## 适用场景

- 在固定语料上对比不同重排序服务的召回与成本
- 复现或审计已发布的重排序评测结果
- 分析重排序失败的个案原因（提示词歧义、顺序敏感性）

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L3: A small, auditable Turkish RAG experiment: does reranking improve passage selection,
> L6: **Current evaluation: 29 October 2026 — 1,044 XQuAD-TR test questions, 240 passages.**
> L7: This is a short-answer benchmark on a small corpus, not a general-purpose RAG leaderboard.

## 星数曲线

```mermaid
xychart-beta
    title "erendikmenn/jev-rag-benchmark 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-25 20 → 2026-12-24 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4477a452b5f6` · [字段定义](../../DATASET.md)*
