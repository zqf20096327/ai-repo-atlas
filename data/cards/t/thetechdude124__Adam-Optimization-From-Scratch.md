# thetechdude124/Adam-Optimization-From-Scratch

⭐ 24 · Jupyter Notebook · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/thetechdude124/Adam-Optimization-From-Scratch) · 个人维护

**从零用 PyTorch 实现 Adam 优化器的学习复现项目**

作者为学习优化算法而做的教程式项目：阅读 Adam 原始论文后，在 `CustomAdam.py` 中从零实现 Adam，并在六个难度递增的三维目标函数上与 SGD、AdaGrad、RMSProp 对比（`Optimizer_Experimentation.ipynb`，每个函数跑 6 万步）。README 用大量篇幅讲解矩估计、偏置修正、信噪比与步长退火等数学原理，并链接原论文与作者的学习笔记。无安装说明，属代码/笔记形式的学习材料。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 CustomAdam.py 中从零实现 Adam（含一阶/二阶矩估计与偏置修正）
- 六个 3D 目标函数上对比 SGD、AdaGrad、RMSProp，各跑 60k 步
- README 逐步推导算法数学原理并链接原论文与学习笔记

## 适用场景

- 想理解 Adam 算法内部数学原理时对照阅读
- 参考从零实现优化器的思路写自己的 PyTorch 优化器
- 查看不同优化器在多峰/病态函数上的收敛轨迹实验

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: The goal of this project is to 1️⃣ learn how optimization methods work mathematically and their theoretical behaviou
> L9: This project was started in an effort to replicate the original 2017 paper! Check it out for more information and a 

## 星数曲线

```mermaid
xychart-beta
    title "thetechdude124/Adam-Optimization-From-Scratch 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-23 24 → 2026-12-24 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `69e8ec82e14c` · [字段定义](../../DATASET.md)*
