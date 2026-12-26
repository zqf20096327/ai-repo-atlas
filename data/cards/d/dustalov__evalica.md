# dustalov/evalica

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dustalov/evalica) · [官网](https://evalica.readthedocs.io/latest/) · 个人维护

**面向开发者的成对比较排行榜评估工具库**

从成对比较或逐项分数对模型排序的评估工具库：提供 Bradley-Terry、Elo、PageRank 等成对排序方法，rank_intervals 判定哪些名次已稳定，alpha 系数度量标注者一致性，judge_check 校验 LLM judge 与人工标注的可信度，并含数据检查与命令行界面。核心以 Rust 编写，同时提供 Python、Rust、JavaScript 三种绑定；附论文、教程与网络演示。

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

- 核心以 Rust 编写，提供 Python/Rust/JavaScript 三种语言绑定
- 成对比较排序（Bradley-Terry、Elo、PageRank）与不确定性度量（covariance）
- rank_intervals 判定已稳定名次，alpha 度量标注者一致性
- judge_check 校验 LLM judge 输出是否可信

## 适用场景

- 由投票或对战数据生成带不确定性的模型排行榜
- 评估多名标注者对同一批条目的一致性
- 检验 LLM judge 与人工标注是否一致并得到修正分数
- 复现公开数据上已发表的排行榜实验结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: **Evalica** [&#x025b;&#x02c8;&#x028b;alit&#x0361;sa] (eh-vah-lee-tsah) ranks models from pairwise comparisons or pe
> L43: |an LLM judge and some human labels|whether to trust the judge, or corrected scores|`judge_check`, and `leaderboard

## 星数曲线

```mermaid
xychart-beta
    title "dustalov/evalica 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-20", "2026-12-26"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-27 67 → 2026-12-26 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `222a6f55cb13` · [字段定义](../../DATASET.md)*
