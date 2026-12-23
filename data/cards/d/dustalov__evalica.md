# dustalov/evalica

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dustalov/evalica) · [官网](https://evalica.readthedocs.io/latest/) · 个人维护

**模型成对比较评估工具库：排名、排行榜与一致性测量**

以 Rust 为核心的评估工具包，从成对比较或逐项分数为模型排名，标注哪些排名已稳定，并测量标注者间一致性。提供 Bradley-Terry、Elo、PageRank 等评分，带置信区间的排行榜，Krippendorff's alpha，以及 LLM 评审与人工标注的对照检查。核心以 Rust 编写，供 Python、Rust、JavaScript 三种语言调用，另附 CLI、教程与 WebArena/SWE-bench 等案例研究。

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

- 成对比较排名：Bradley-Terry、Elo、PageRank 等多种方法
- 排行榜输出置信与排名区间，指示排名是否已稳定
- 核心 Rust 实现，提供 Python/Rust/JavaScript 三端接口
- 检查 LLM 评审与人工标注者的一致性

## 适用场景

- 从人工成对偏好数据构建模型排行榜
- 评估 LLM-as-a-judge 与人工标注的一致程度
- 对标注一致性（Krippendorff's alpha）做量化检查

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: **Evalica** [&#x025b;&#x02c8;&#x028b;alit&#x0361;sa] (eh-vah-lee-tsah) ranks models from pairwise comparisons or pe
> L34: Evalica also computes Elo, eigenvector, PageRank and other ratings; leaderboards with confidence and rank intervals

## 星数曲线

```mermaid
xychart-beta
    title "dustalov/evalica 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-20", "2026-12-23"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-24 67 → 2026-12-23 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `925ad9c8a87c` · [字段定义](../../DATASET.md)*
