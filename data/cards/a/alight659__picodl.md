# alight659/picodl

⭐ 10 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/alight659/picodl) · [官网](https://picodl.vercel.app) · 个人维护

**学习用途的纯 numpy 从零实现深度学习库**

用 Python 从零构建的微型深度学习库：自动微分引擎、层、损失函数、优化器与训练循环均基于纯 numpy 实现，底层不依赖 PyTorch/TensorFlow 等框架。提供 pip 安装与 pytest 测试入口，README 含可运行的样例模型代码。当前无 GPU 加速（列在 TODO），作者计划以自写 C 模块替换 numpy 后端。适合需要逐行理解梯度与算子实现的读者。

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

- 从零实现的 autograd 引擎与神经网络组件（层/损失/优化器/训练循环）
- 全部算子基于纯 numpy，无隐藏底层框架
- 提供 pip 安装与 pytest 测试入口
- 样例模型代码演示 NeuralNet/Linear/GELU/CrossEntropyLoss 用法

## 适用场景

- 学习自动微分与神经网络底层实现原理
- 在无 GPU/CUDA 的 CPU 环境训练小型模型
- 作为教学或实验用途的极简深度学习代码库

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A tiny deep learning library built from scratch in Python - autograd engine, layers, losses, optimizers, and a train

## 星数曲线

```mermaid
xychart-beta
    title "alight659/picodl 星数(近 2 点)"
    x-axis ["2026-10-22", "2026-12-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-10-22 10 → 2026-12-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `dd7dd33e54ad` · [字段定义](../../DATASET.md)*
