# jefkine/zeta-learn

⭐ 41 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jefkine/zeta-learn) · [官网](https://zeta-learn.com/) · 个人维护

**给研究者与学生的 numpy 极简机器学习原型库**

基于 numpy 与 matplotlib 构建的 Python 机器学习库，提供 Keras 风格 Sequential API，覆盖 PCA、K-Means、CNN、RNN/GRU/LSTM、自编码器、GAN、回归等模型，附可运行示例目录。2.1 版加入 MultiHeadAttention、TransformerBlock 及 GPT（decoder-only 文本生成）与 encoder-decoder Transformer 模型。梯度支持手写 backward 与 tape 自动微分两种模式（ZTLEARN_DIFF 切换），权重可存取 .npz 文件。torch 仅作为可选 CPU 后端。定位面向研究者与学生理解机器学习算法。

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

- Keras 风格 Sequential API，含 Parameter/layer 机制与参数命名规则
- 手写 backward 与 reverse-mode tape 两种微分引擎可切换
- 支持 GPT 文本生成与 encoder-decoder Transformer（seq2seq 翻译）
- 权重与优化器状态可存取 .npz 文件，支持续训

## 适用场景

- 学习机器学习算法的内部实现细节
- 快速搭建小型神经网络原型
- 运行手写数字识别、回归、聚类等示例
- 逐层手写方式构建 Transformer/GPT 模型

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L2: zeta-learn is a minimalistic python machine learning library designed to deliver
> L19:  - Keras like Sequential API for building models.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8b21fa2ab6da` · [字段定义](../../DATASET.md)*
