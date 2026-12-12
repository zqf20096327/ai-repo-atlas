# dustalov/evalica

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/dustalov/evalica) · [官网](https://evalica.readthedocs.io/latest/) · 个人维护

**给研究者做配对比较排名与排行榜的统计评估工具包**

统计评估工具包，结合 Rust 实现与 Python API，对配对比较数据计算排名、可靠性度量与不确定性估计。实现方法包括 Bradley–Terry、Elo、PageRank、计数、平均胜率、特征值、Newman 及 Krippendorff's alpha（支持多种距离度量与 bootstrap 置信区间）。提供 Python API、命令行接口与内置 Gradio Web 应用，兼容 NumPy 数组与 pandas 数据框。主题标签涉及 arena、leaderboard、llm 等场景。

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

- Rust 实现结合 Python API，兼容 NumPy 数组与 pandas 数据框
- 实现 Bradley–Terry、Elo、PageRank 等 8 种排名/可靠性方法（Python 与 Rust 双实现）
- 支持 Krippendorff's alpha 的多种距离度量与 bootstrap 置信区间
- 提供 CLI 与内置 Gradio Web 应用两种使用方式

## 适用场景

- 对 chatbot arena 式的配对比较结果计算模型排名
- 用 CLI 在 shell 脚本中批量计算排行榜分数
- 评估多名标注者评分数据的一致性（inter-rater reliability）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: **Evalica** [&#x025b;&#x02c8;&#x028b;alit&#x0361;sa] (eh-vah-lee-tsah) is an evaluation toolkit for statistical ana
> L115: - Ustalov, D. Reliable, Reproducible, and Really Fast Leaderboards with Evalica. 2025. Proceedings of the 31st Int

## 星数曲线

```mermaid
xychart-beta
    title "dustalov/evalica 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-12-02", "2026-12-12"]
    y-axis "stars" 66 --> 69
    line [68, 67, 68, 68]
```

2026-11-13 68 → 2026-12-12 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c5129dc3ef6a` · [字段定义](../../DATASET.md)*
