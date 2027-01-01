# lechmazur/writing

⭐ 503 · 推送 2026-12-24 · [GitHub](https://github.com/lechmazur/writing) · 个人维护

**LLM 短篇创意写作基准：多评估模型对同一写作任务排名**

该仓库是一个 LLM 创意写作基准：要求各写作模型按相同约束性写作简报（含 10 个必须融入的故事要素）生成 600–800 词短篇故事，再由多个评估模型以两种顺序成对阅读并判定优劣，汇总为相对分数。README 记录 76 个写作模型、1375 组直接配对、22200 个故事配对、144623 次判定，提供排行榜（含 95% bootstrap 区间与估计胜率）、成对胜负热力图与逐对 qualitative 分析，并标注各模型的完成率与重试等覆盖度细节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 76 个写作模型、144,623 次成对判定的排行榜
- 评估模型以两种阅读顺序成对评审，输出相对分数与 95% bootstrap 区间
- 600–800 词约束下按 10 个必须故事要素生成短篇
- 提供成对胜负热力图与逐对比对的定性分析链接

## 适用场景

- 查看各 LLM 在约束性创意写作任务上的相对排名
- 为模型选型参考短篇故事生成能力的成对比较结果
- 了解评估流程中的完成率、重试与覆盖度细节

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This benchmark compares short stories written to the same constrained creative briefs. Separate evaluator models rea
> L11: The ranking combines judgments from earlier and newer evaluator models. It covers **76 writer models**, **1,375 dir

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/writing 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 482 --> 506
    line [484, 485, 486, 487, 488, 489, 491, 494, 495, 500, 502, 503, 504, 503]
```

2026-12-03 484 → 2027-01-01 503（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `21a37caabd0e` · [字段定义](../../DATASET.md)*
