# jefkine/zeta-learn

⭐ 41 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jefkine/zeta-learn) · [官网](https://zeta-learn.com/) · 个人维护

**面向学习者与研究者的极简 numpy 机器学习库**

基于 numpy 与 matplotlib 构建的极简 Python 机器学习库，提供类 Keras 的 Sequential API、手写 backward 与 tape 两种自动微分模式、参数保存/加载（.npz）与优化器状态恢复。定位为研究者与学生的模型原型实现与学习资源，附大量可运行示例（PCA、K-Means、CNN、回归等）与基准脚本。Python 3.5+，MIT 许可，torch 为可选 CPU 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类 Keras Sequential API 构建模型
- manual 与 auto（reverse-mode tape）两种微分模式可切换
- 权重与优化器状态以 .npz 保存/加载，支持续训
- 示例覆盖 PCA、K-Means、CNN、RNN/GRU/LSTM、线性/多项式回归

## 适用场景

- 通过直白算法实现理解机器学习原理
- 快速搭建小型模型做原型实验
- 查阅 CNN/RNN/回归等可运行示例教学代码

## 场景标签

`教程课程` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2: zeta-learn is a minimalistic python machine learning library designed to deliver
> L19:  - Keras like Sequential API for building models.

## 星数曲线

```mermaid
xychart-beta
    title "jefkine/zeta-learn 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-12-14 40 → 2026-12-19 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ad04d04e554b` · [字段定义](../../DATASET.md)*
