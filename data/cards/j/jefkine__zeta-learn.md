# jefkine/zeta-learn

⭐ 40 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/jefkine/zeta-learn) · [官网](https://zeta-learn.com/) · 个人维护

**面向科研与学生的轻量 NumPy 机器学习原型库**

基于 numpy 与 matplotlib 的极简 Python 机器学习库，提供类 Keras 的 Sequential API 用于快速模型原型构建。支持手写 backward 与反向模式 tape 两种自动微分方式（ZTLEARN_DIFF 切换），版本 2.0 提供 Parameter 抽象、模型权重保存/加载及优化器状态恢复。示例覆盖 PCA、K-Means、CNN、回归等，README 明确面向研究人员与学生作为学习资源。依赖 numpy/matplotlib，torch 为可选 CPU 后端。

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

- 类 Keras Sequential API 构建模型，基于 numpy/matplotlib 实现
- manual 与 auto 两种微分引擎可选（ZTLEARN_DIFF 切换）
- 权重与优化器状态保存至 .npz 并可恢复继续训练
- 自带 PCA、K-Means、CNN、回归等可实现示例

## 适用场景

- 学习和理解机器学习算法的实现细节
- 快速搭建 CNN/回归等模型做原型实验
- 教学场景中演示神经网络前向与反向传播

## 场景标签

`教程课程` `科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L2: zeta-learn is a minimalistic python machine learning library designed to deliver
> L19:  - Keras like Sequential API for building models.
> L57: Gradients come from each layer's hand-written ``backward`` (``manual``, the default) or from a

## 星数曲线

```mermaid
xychart-beta
    title "jefkine/zeta-learn 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-12-14 40 → 2026-12-16 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `fec26bdaf674` · [字段定义](../../DATASET.md)*
