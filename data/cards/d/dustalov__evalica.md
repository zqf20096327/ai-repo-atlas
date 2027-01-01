# dustalov/evalica

⭐ 85 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dustalov/evalica) · [官网](https://evalica.readthedocs.io/latest/) · 个人维护

**给模型评测者的排序统计工具包：从两两比较生成排行榜**

以 Rust 为核心、提供 Python/Rust/JavaScript 三语言绑定的评测工具包：从成对比较或逐项分数出发计算模型排名（Bradley-Terry、Elo、PageRank 等主题标签所示），用 covariance 度量分数不确定性，用 rank_intervals 判定排名是否稳定，并提供标注者一致性度量（alpha 置信区间）、LLM judge 与人工标签的一致性检验（judge_check）及数据量检查（lint）。提供 CLI、教程、公开数据复现案例与 Web demo，附 COLING 2025 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 成对比较/逐项分数→带不确定性度量的排名
- rank_intervals 判定哪些排名已稳定
- judge_check 检验 LLM judge 是否可信并给出校正分数
- 核心 Rust 实现，Python/Rust/JavaScript 三端可用

## 适用场景

- 把两两比较投票结果整理成带不确定性说明的排行榜
- 评测 LLM judge 输出与人工标注的一致性
- 多位标注者对同批条目标注时度量一致性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: **Evalica** [&#x025b;&#x02c8;&#x028b;alit&#x0361;sa] (eh-vah-lee-tsah) ranks models from pairwise comparisons or pe
> L43: |an LLM judge and some human labels|whether to trust the judge, or corrected scores|`judge_check`, and `leaderboard

## 星数曲线

```mermaid
xychart-beta
    title "dustalov/evalica 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-20", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 67 --> 86
    line [68, 69, 70, 83, 84, 85, 85]
```

2026-12-03 68 → 2027-01-01 85（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5fd069cc7c2b` · [字段定义](../../DATASET.md)*
