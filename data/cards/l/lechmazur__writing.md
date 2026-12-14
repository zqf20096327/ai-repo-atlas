# lechmazur/writing

⭐ 491 · 推送 2026-12-12 · [GitHub](https://github.com/lechmazur/writing) · 个人维护

**对 LLM 短篇创意写作能力的约束式基准评测与排行榜**

该仓库是一个 LLM 创意写作基准：向各写作模型给出含 10 个强制故事要素的相同创作提示，收集 600–800 词短篇故事，再由多个评审模型双向阅读配对故事并判定优劣，生成相对分数。README 给出覆盖 68 个写作模型、138,084 次评审的排行榜、bootstrap 区间、成对比较热图与评审者一致性矩阵，并记录未完成故事、拒绝重试等覆盖情况。面向研究者与模型使用者提供评测数据与比较结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约束式提示（10 个强制故事要素）生成配对短篇故事
- 多评审模型双向盲评产出相对分数与 95% bootstrap 区间
- 覆盖 68 个写作模型、21,109 组故事对、138,084 次判定
- 提供成对比较热图与评审者一致性矩阵

## 适用场景

- 查看各 LLM 在受约束创意写作任务上的相对表现
- 比较同系列不同版本模型的写作差异
- 了解评测方法论：配对盲评、重采样与覆盖度说明

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # LLM Creative Story-Writing Benchmark
> L3: This benchmark compares short stories written to the same constrained creative briefs. Separate evaluator models rea
> L11: The ranking combines judgments from earlier and newer evaluator models. It covers **68 writer models**, **1,193 dir

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/writing 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 468 --> 493
    line [470, 474, 475, 476, 477, 478, 479, 481, 483, 484, 485, 486, 487, 488, 489, 491]
```

2026-11-15 470 → 2026-12-14 491（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `978cf6aa1698` · [字段定义](../../DATASET.md)*
