# ataturhan21/MNIST-Digit-Classification-PyTorch

⭐ 23 · Jupyter Notebook · 推送 2026-12-22 · [GitHub](https://github.com/ataturhan21/MNIST-Digit-Classification-PyTorch) · [官网](https://ataturhan21.github.io/MNIST-Digit-Classification-PyTorch/) · 个人维护

**PyTorch 全连接网络训练 notebook：跑 Kaggle Digit Recognizer 并导出提交**

面向 Kaggle Digit Recognizer 竞赛的 Jupyter notebook：读取带标签与不带标签的像素 CSV，将 784 维像素归一化后按 80/20 切分训练/验证集，训练 784→128→64→10 的全连接网络（ReLU、交叉熵、Adam、批 64、10 epoch），生成 submission.csv。README 说明代码仅在 CPU 上运行、未使用 GPU，权重与数据集不随仓库提供，仓库未附带开源许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全连接网络 784→128→64→10，批 64、10 epoch 训练
- 按样本数加权计算训练/验证损失，含部分批次处理
- 固定随机种子与验证切分以支持复现
- 提供基于 NumPy 的 unittest 指标校验与 GitHub Actions 工作流

## 适用场景

- 参加 Kaggle Digit Recognizer 竞赛并生成提交文件
- 在 Kaggle 或本地 Jupyter 环境运行一个基线分类 notebook
- 学习 PyTorch 训练循环与指标计算的实现方式

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: A notebook for Kaggle's Digit Recognizer competition. It reads labeled and unlabeled pixel CSV files, trains a fully
> L11: - Train a 784 → 128 → 64 → 10 network with ReLU activations, cross-entropy loss, and Adam at a learning rate of 0.0

## 星数曲线

```mermaid
xychart-beta
    title "ataturhan21/MNIST-Digit-Classification-PyTorch 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f773b7a6eb73` · [字段定义](../../DATASET.md)*
