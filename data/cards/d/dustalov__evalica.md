# dustalov/evalica

⭐ 85 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dustalov/evalica) · [官网](https://evalica.readthedocs.io/latest/) · 个人维护

**从成对比较与打分排序模型的多语言评测工具库**

以 Rust 实现核心、提供 Python/Rust/JavaScript 三语言绑定的评测工具库：从成对比较或逐项得分出发排序模型，输出排名及其不确定性（covariance、rank_intervals 判定排名是否稳定），支持 Bradley-Terry、Elo、PageRank 等方法、排行榜构建、标注者一致性度量（alpha 置信区间）与 LLM judge 校验（judge_check），并提供 lint 数据检查与命令行接口。配套教程、公开数据复现案例、Web demo，另有发表在 COLING 2025 的论文。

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

- 核心为 Rust 实现，运行于 Python、Rust 与 JavaScript
- Bradley-Terry、Elo、PageRank 等成对比较方法与不确定性估计
- 标注者一致性度量与 LLM judge 可信度校验（judge_check）
- 提供文档、教程、CLI 与 Web demo

## 适用场景

- 由投票/对战数据构建带不确定性说明的模型排行榜
- 评估多名标注者标签的一致程度
- 检验 LLM judge 与人工标签的一致性并校正得分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: **Evalica** [&#x025b;&#x02c8;&#x028b;alit&#x0361;sa] (eh-vah-lee-tsah) ranks models from pairwise comparisons or pe
> L44: |an LLM judge and some human labels|whether to trust the judge, or corrected scores|`judge_check`, and `leaderboard

## 星数曲线

```mermaid
xychart-beta
    title "dustalov/evalica 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 67 --> 86
    line [68, 69, 70, 83, 84, 85, 85]
```

2026-12-04 68 → 2027-01-02 85（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `299f49566cec` · [字段定义](../../DATASET.md)*
