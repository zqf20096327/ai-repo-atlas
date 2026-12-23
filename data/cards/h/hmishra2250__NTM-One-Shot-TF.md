# hmishra2250/NTM-One-Shot-TF

⭐ 237 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/hmishra2250/NTM-One-Shot-TF) · 个人维护

**研究者和学习者复现 MANN 单样本学习实验的 TensorFlow 实现**

基于 2016 年论文《One-shot Learning with Memory-Augmented Neural Networks》的 TensorFlow 实现，由作者于 2017 年完成。模型由 LSTM 控制器、外部记忆读写（余弦相似度读取）组成，在 Omniglot 字符数据集上以 episode 方式训练：每步输入字符图像与上一步标签，网络需预测当前标签。代码保留为早期研究项目，最后兼容版本为 TensorFlow 1.x，使用 Python 2 语法，未验证与当前环境的兼容性，也未记录论文基准结果的复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LSTM 控制器 + 外部记忆读写（余弦相似度读取）的 MANN 实现
- Omniglot 数据集上的 episode 式单样本学习实验
- 按类出现次数分组的准确率统计
- MIT 许可的开源代码与实现历史

## 适用场景

- 学习记忆增强神经网络的具体实现机制
- 在 Omniglot 上运行单样本学习实验
- 查阅延迟标签供给的训练循环设计

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A TensorFlow implementation of *One-shot Learning with Memory-Augmented Neural Networks*, built by **Himadri Mishra 
> L5: The implementation combines an LSTM controller, memory reads and writes, and an Omniglot experiment. It remains here

## 星数曲线

```mermaid
xychart-beta
    title "hmishra2250/NTM-One-Shot-TF 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 236 --> 238
    line [237, 237]
```

2026-12-21 237 → 2026-12-23 237（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fd24c36bac9b` · [字段定义](../../DATASET.md)*
