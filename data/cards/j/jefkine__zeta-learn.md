# jefkine/zeta-learn

⭐ 41 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jefkine/zeta-learn) · [官网](https://zeta-learn.com/) · 个人维护

**面向研究者和学生的极简 Python 机器学习原型库**

基于 numpy 与 matplotlib 构建的轻量机器学习库，提供类 Keras 的 Sequential API 构建模型，覆盖 PCA、K-Means、CNN、RNN/GRU/LSTM、回归等算法，并附可直接运行的示例目录。版本 2.1 加入注意力与 Transformer 层，提供 GPT 与 encoder-decoder Transformer 模型及文本生成、翻译接口。梯度支持手写 backward 与反向模式 tape 两种模式，模型权重可保存为 .npz 并连同优化器状态恢复，供继续训练。面向希望通过简洁算法实现理解机器学习的研究者与学生。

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

- 类 Keras Sequential API，示例目录含已实现的机器学习模型
- v2.1 提供 MultiHeadAttention、TransformerBlock、GPT 与 seq2seq Transformer
- 手写 backward 与反向模式 tape（ZTLEARN_DIFF=auto）两种求导模式
- 权重与优化器状态保存为 .npz，支持训练恢复；含 CNN/RNN 批次基准脚本

## 适用场景

- 在教学中逐层理解神经网络前向与反向传播的实现
- 快速搭建 CNN/RNN/Transformer 原型并训练
- 运行自带的 PCA、K-Means、回归等示例学习算法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L2: zeta-learn is a minimalistic python machine learning library designed to deliver
> L5: zeta-learn aims to provide an extensive understanding of machine learning through
> L7: it a useful resource for researchers and students.

## 星数曲线

```mermaid
xychart-beta
    title "jefkine/zeta-learn 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-20", "2026-12-22"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-14 40 → 2026-12-22 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e96799647643` · [字段定义](../../DATASET.md)*
