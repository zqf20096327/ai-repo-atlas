# dustalov/evalica

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dustalov/evalica) · [官网](https://evalica.readthedocs.io/latest/) · 个人维护

**给开发者做模型排名评估的工具库：成对比较→排行榜**

Evalica 是一个模型评估工具库：从成对比较结果或逐项分数出发计算模型排名（Bradley-Terry、Elo、特征向量、PageRank 等），输出带置信区间与排名区间的排行榜，并计算 Krippendorff's alpha 衡量标注者一致性，还可检验 LLM 评审与人工标注的吻合度。核心以 Rust 实现，提供 Python、Rust、JavaScript 三种接口及命令行界面，附文档教程、WebDev Arena/SWE-bench 等案例研究与 web demo。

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

- 从成对比较计算 Bradley-Terry、Elo、PageRank 等多种评分排名
- 输出带置信区间与排名区间的排行榜
- 核心用 Rust 编写，提供 Python/Rust/JavaScript 三种运行方式
- 支持检验 LLM 评审与人工标注者的一致性

## 适用场景

- 为模型竞技场类项目从投票数据生成排行榜
- 评估 LLM-as-judge 与人工标注的一致程度
- 对标注数据计算多个标注者间的一致性系数

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: **Evalica** [&#x025b;&#x02c8;&#x028b;alit&#x0361;sa] (eh-vah-lee-tsah) ranks models from pairwise comparisons or pe
> L30: Evalica also computes Elo, eigenvector, PageRank and other ratings; leaderboards with confidence and rank intervals

## 星数曲线

```mermaid
xychart-beta
    title "dustalov/evalica 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-20", "2026-12-21"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-22 67 → 2026-12-21 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3aedf3296592` · [字段定义](../../DATASET.md)*
