# imlrz/DeepResearch-Bench-II

⭐ 105 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/imlrz/DeepResearch-Bench-II) · [官网](https://arxiv.org/abs/2601.08536) · 组织维护 · 中文 README

**面向深度研究 agent 的专家报告 rubric 评测基准与评测管线**

DeepResearch Bench II 仓库包含两部分：基于 132 篇专家撰写的 CC BY 授权报告构建的基准（9,430 条二值 rubric，覆盖信息召回、分析、呈现三个维度），以及一个轻量评测管线——读取 DOCX/Markdown 格式的模型报告，按 tasks_and_rubrics.jsonl 中的任务与 rubric 分批调用 GPT-5.5 打分，输出逐条评分、理由与证据，并通过 aggregate_scores.py 汇总为 CSV。评测管线仅处理纯文本输入，嵌入图片被忽略；官方评测依赖可访问 GPT-5.5 的 OpenAI 或兼容 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 132 篇专家报告拆解为 9,430 条可验证二值 rubric（召回/分析/呈现三维度）
- 评测管线分批调用 GPT-5.5 对每条 rubric 打分并汇总 token 用量
- 提供官网、排行榜与 Hugging Face 数据集
- LLM extraction + 自评迭代 + 人工修订 + 专家复核的四阶段 rubric 构建流程

## 适用场景

- 为我们的 deep research 系统申请官方排行榜评测
- 本地跑评测管线给生成的报告按 rubric 打分
- 研究 LLM-as-judge 评测器与人工标注的一致性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L59: DeepResearch Bench II addresses key limitations of existing deep research benchmarks by combining:
> L68: This repository (`DeepResearch-Bench-II`) contains a **lightweight evaluation pipeline** that:
> L72: - Invokes GPT-5.5 to **score each rubric item** in batches, producing:
> L93: After license filtering and quality screening, we retain **132 expert-authored reports**, which become the basis fo

## 星数曲线

```mermaid
xychart-beta
    title "imlrz/DeepResearch-Bench-II 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05"]
    y-axis "stars" 95 --> 106
    line [99, 96, 98, 99, 100, 101, 102, 103, 104, 105, 105]
```

2026-11-02 99 → 2026-12-05 105（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ddcb9b415673` · [字段定义](../../DATASET.md)*
