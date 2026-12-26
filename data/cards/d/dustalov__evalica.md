# dustalov/evalica

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dustalov/evalica) · [官网](https://evalica.readthedocs.io/latest/) · 个人维护

**为模型评测者提供成对比较排序与排行榜计算的库**

Evalica 是一个模型评测工具库：从成对比较或逐项分数计算模型排名（Bradley-Terry、Elo、特征向量、PageRank 等），输出带置信区间与排名区间的排行榜，并支持标注者一致性（Krippendorff's alpha）与 LLM 评判者对人类标注的校验。核心以 Rust 实现，提供 Python、Rust、JavaScript 三语言绑定及命令行界面，文档含 WebDev Arena、SWE-bench 等案例教程，另有网页演示。作者提供论文及复现实验代码目录。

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

- 核心以 Rust 编写，提供 Python/Rust/JavaScript 三语言接口
- 计算 Bradley-Terry、Elo、PageRank 等评分与带置信区间的排行榜
- 支持 Krippendorff's alpha 与 LLM 评判者对人类标注的校验
- 提供 CLI、网页演示与论文复现代码目录 coling2025

## 适用场景

- 从模型成对对战记录生成带置信区间的排行榜
- 检验 LLM 评判结果与人类标注的一致性
- 计算标注者间一致性指标

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: **Evalica** [&#x025b;&#x02c8;&#x028b;alit&#x0361;sa] (eh-vah-lee-tsah) ranks models from pairwise comparisons or pe
> L34: Evalica also computes Elo, eigenvector, PageRank and other ratings; leaderboards with confidence and rank intervals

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7d5e3d1a6559` · [字段定义](../../DATASET.md)*
