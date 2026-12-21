# vectara/hallucination-leaderboard

⭐ 3,339 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/vectara/hallucination-leaderboard) · [官网](https://vectara.com) · 组织维护

**评估 LLM 摘要文档时产生幻觉频率的排行榜**

由 Vectara 维护的公开 LLM 排行榜，使用其 HHEM-2.3 商业幻觉评估模型计算各 LLM 在摘要短文档时引入幻觉的频率；榜单覆盖 130 余个模型，给出幻觉率、事实一致性率、回答率与平均摘要长度四项指标。数据集含 7700 余篇文章，不公开以避免过拟合；评估时使用 temperature=0 调用各模型 API，采用固定的摘要提示词，并在 Hugging Face 提供交互式版本。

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

- 基于 HHEM-2.3 评估模型计算幻觉率排名
- 数据集含 7700 余篇多领域文章，长度 50 至 24K 词
- 指标含幻觉率、事实一致性率、回答率与摘要长度
- 附带所用提示词与 API 集成细节说明

## 适用场景

- 选型时参考各 LLM 在摘要任务上的幻觉率
- 为 RAG 或 agent 系统选择作为摘要器的事实一致性模型
- 了解幻觉检测相关研究方向与论文

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Public LLM leaderboard computed using Vectara's Hallucination Evaluation Model, also known as HHEM. This evaluates h
> L163: ## Methodology

## 星数曲线

```mermaid
xychart-beta
    title "vectara/hallucination-leaderboard 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3328 --> 3340
    line [3329, 3330, 3331, 3333, 3334, 3333, 3335, 3334, 3335, 3334, 3335, 3334, 3335, 3336, 3335, 3337, 3338, 3339]
```

2026-11-22 3,329 → 2026-12-21 3,339（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6d604ea11e73` · [字段定义](../../DATASET.md)*
