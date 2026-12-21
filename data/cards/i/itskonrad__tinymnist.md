# itskonrad/tinymnist

⭐ 1,290 · C · MIT · 推送 2026-12-03 · [GitHub](https://github.com/itskonrad/tinymnist) · [官网](https://itskonrad.com/blog/neural-network-in-200-lines-of-c/) · 个人维护

**纯 C 实现的极简 MNIST 手写数字分类神经网络**

用纯 C 编写的极简神经网络实现，约 250 行代码，除 C 标准库外无其他依赖，用于学习分类 MNIST 手写数字。网络结构为 784→256(ReLU)→10(softmax)，采用交叉熵损失与带动量的 SGD 训练；README 称约 10 秒训练即可达到约 98% 测试准确率。仓库自带 MNIST 训练数据（data/ 目录），通过 gcc 一条命令编译后运行，超参数通过 main.c 顶部的 #define 调整，许可证为 MIT。适合想从零理解神经网络实现的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C 实现，约 250 行，无标准库之外依赖
- 784→256(ReLU)→10(softmax) 结构，交叉熵损失 + 动量 SGD
- 仓库内含 MNIST 训练数据，gcc 单命令编译
- HIDDEN_SIZE、LEARNING_RATE、EPOCHS 等超参可经 #define 配置

## 适用场景

- 从零学习神经网络前向传播与反向传播实现
- 在无 Python/依赖环境中训练运行 MNIST 分类
- 以极小代码量复现手写数字识别实验

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L8: **tinymnist** is a minimal neural network in pure C that learns to classify handwritten MNIST digits. ~250 lines, no
> L10: **784 → 256 (ReLU) → 10 (softmax)** · cross-entropy loss · SGD with momentum

## 星数曲线

```mermaid
xychart-beta
    title "itskonrad/tinymnist 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-15", "2026-12-21"]
    y-axis "stars" 1289 --> 1293
    line [1292, 1291, 1290, 1290]
```

2026-12-04 1,292 → 2026-12-21 1,290（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `03f29894a4f1` · [字段定义](../../DATASET.md)*
