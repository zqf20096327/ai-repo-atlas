# benchopt/benchopt

⭐ 365 · Python · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/benchopt/benchopt) · [官网](https://benchopt.github.io) · 组织维护

**可复现 ML/优化方法基准测试框架：同数据同指标公平比较**

Python 编写的基准测试框架，将数据、指标与方法组织成 benchmark，自动运行各方法并生成图表。每个方法声明自身依赖并运行于独立环境，框架负责缓存结果、固定随机种子、重复实验与一致性评分。支持本地或 SLURM 并行运行、性能剖析与交互式报告，方法可用 Python、R、Julia 或 C/C++ 编译二进制实现。通过 pip 安装，官方维护多个现成 benchmark 仓库供克隆复用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个命令安装并重跑整个基准比较，结果可在他人机器上复现
- 并行运行（本地/SLURM）、缓存与检查点、固定种子与组件测试
- 方法可用 Python、R、Julia、C/C++ 等多种语言实现
- 提供面向编程 agent 的 agent skills

## 适用场景

- 为自己的优化方法与基线在同数据同指标下做可复现比较
- 组织竞赛：用同一代码对隐藏测试集评分并生成排行榜
- 维护领域参考 benchmark，经 PR 持续收录方法与数据集

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Compare AI and optimization methods, fairly and reproducibly.**
> L16: - **Code others can actually rerun.** Each method declares its dependencies,
> L71: - methods in `many programming languages <https://benchopt.github.io/dev/user_guide/solver_languages.html>`_:

## 星数曲线

```mermaid
xychart-beta
    title "benchopt/benchopt 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 327 --> 368
    line [330, 358, 359, 360, 359, 360, 361, 363, 364, 365, 365]
```

2026-11-07 330 → 2026-12-07 365（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0b78519a556a` · [字段定义](../../DATASET.md)*
