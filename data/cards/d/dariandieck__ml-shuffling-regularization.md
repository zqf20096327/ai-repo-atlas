# dariandieck/ml-shuffling-regularization

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-11-30 · [GitHub](https://github.com/dariandieck/ml-shuffling-regularization) · 个人维护

**验证数据打乱是否提升泛化的确定性 PyTorch 实验复现库**

来自课堂问题的可复现实验项目：以无正则化的 MLP 在 MNIST 与 Fashion-MNIST 上对比 5 种数据打乱变体（不打乱/仅批次顺序/批内打乱/全重排/按类排序），每组 20 个配对种子、共 300 次训练，全部确定性并可单命令重跑。提供 uv/pip 两种环境搭建、CLI 流水线（训练+分析出图）、4 个讲解型 Notebook，并附全部 300 次运行的 CSV 结果。作者声明这是小型项目而非学术论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 5 种打乱变体 × 20 种子 × 3 实验共 300 次确定性训练
- 单命令流水线：shuffling run / analyse / all
- 内置 A vs C 控制组设计以区分噪声与效应
- 全部 300 次运行的 CSV 结果随仓库提供，可跳过训练直接分析

## 适用场景

- 复现或扩展打乱与泛化关系的对照实验
- 教学场景演示 mini-batch SGD 中打乱的两种作用机制
- 作为确定性 PyTorch 实验工程的参考结构

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L11: Ein kleines, bewusst simples Experiment dazu: ein MLP ohne jede Regularisierung, fünf Arten, die Daten (nicht) zu s
> L41: > Das ist ein kleines Projekt, keine wissenschaftliche Arbeit. Ich habe versucht, sauber zu arbeiten (gepaartes Des

## 星数曲线

```mermaid
xychart-beta
    title "dariandieck/ml-shuffling-regularization 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `133f507e747c` · [字段定义](../../DATASET.md)*
