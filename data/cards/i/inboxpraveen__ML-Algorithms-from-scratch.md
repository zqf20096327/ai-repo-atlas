# inboxpraveen/ML-Algorithms-from-scratch

⭐ 29 · Python · GPL-3.0 · 推送 2026-10-28 · [GitHub](https://github.com/inboxpraveen/ML-Algorithms-from-scratch) · [官网](https://inboxpraveen.github.io/projects/project-5.html) · 个人维护

**用纯 NumPy 从零实现 28 个机器学习算法的教学代码库**

以教学为目的的实现集合：28 个算法（线性回归、决策树、XGBoost、UMAP、HMM、Prophet、Learning-to-Rank 等）各含一个可运行的 .py 演示与一份 .md 指南，指南逐步推导数学公式并映射到代码行，标注与标准算法的简化差异。所有实现只用 NumPy，演示内置合成数据、固定随机种子，并有 pytest 套件验证全部 28 个演示可运行。编号即推荐学习顺序，分五个阶段组织。作者声明这些是参考实现，速度为 scikit-learn 的 20-300 倍慢，不建议用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个算法纯 NumPy 实现，每个含可运行 demo 与数学推导指南
- 指南将公式逐行映射到代码，并设 Simplifications 章节说明与标准实现的差异
- 演示固定随机种子、内置合成数据，无需下载数据集
- pytest 套件验证全部 28 个演示在 Python 3.10-3.12 可运行

## 适用场景

- 按五个阶段系统学习机器学习算法原理
- 准备数据科学岗位的技术面试
- 教师为课程寻找可运行、可复现的教学示例
- 将实现作为参照来核对自己代码的行为

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L12: XGBoost, UMAP and learning-to-rank. Each one comes with a runnable demo and a guide that
> L18: - Students learning machine learning fundamentals
> L41: - **Honest about shortcuts**: where an implementation simplifies the canonical algorithm, its

## 星数曲线

```mermaid
xychart-beta
    title "inboxpraveen/ML-Algorithms-from-scratch 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-23", "2026-12-24"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-25 28 → 2026-12-24 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e7013d0c96c6` · [字段定义](../../DATASET.md)*
