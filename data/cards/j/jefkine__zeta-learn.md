# jefkine/zeta-learn

⭐ 41 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jefkine/zeta-learn) · [官网](https://zeta-learn.com/) · 个人维护

**基于 numpy 的极简 Python 机器学习库，面向研究者与学生**

zeta-learn 是构建在 numpy 与 matplotlib 之上的 Python 机器学习库，目标是让模型原型搭建快速直观，作为研究者与学生的学习资源。提供 Keras 风格的 Sequential API，支持密集、卷积、池化、循环（RNN/GRU/LSTM）、注意力与 Transformer 层，包含 GPT 与编码器-解码器 Transformer 模型；梯度来自手写 backward 或自动微分（manual/auto 两种模式，环境变量或代码切换）；numpy 为默认后端，PyTorch（仅 CPU）为可选第二后端；附带示例目录、基准脚本与模型权重保存/加载（.npz）。要求 Python 3.9+，MIT 许可。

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

- Keras 风格 Sequential API 与多种层类型（卷积/循环/注意力/Transformer）
- 手写 backward 与 tape 式自动微分两种求导模式
- numpy 默认后端，PyTorch（CPU）可选第二后端
- 示例目录、单元/集成/回归测试套件与基准脚本

## 适用场景

- 为机器学习课程与算法学习实现和运行模型示例
- 快速原型化小型神经网络并查看逐 epoch 损失与图表
- 对比 manual 与 auto 微分模式或 numpy 与 torch 后端的训练表现

## 场景标签

 · 领域:机器学习/深度学习库

## 证据(README 行号)

> L2: zeta-learn is a minimalistic python machine learning library designed to deliver
> L5: zeta-learn aims to provide an extensive understanding of machine learning through
> L23:  - Dense, convolution, pooling, recurrent (RNN, GRU, LSTM), normalisation, attention and transformer layers.

## 星数曲线

```mermaid
xychart-beta
    title "jefkine/zeta-learn 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-20", "2026-12-26"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-14 40 → 2026-12-26 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6398062dd2f0` · [字段定义](../../DATASET.md)*
