# voyager67/Neural-Networks-Playground

⭐ 25 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/voyager67/Neural-Networks-Playground) · [官网](https://voyager67.github.io/Neural-Networks-Playground/) · 个人维护

**浏览器中训练并可视化小型 MLP 的交互式学习实验室**

一个本地优先的神经网络教学实验室：浏览器端用无依赖 JavaScript 引擎训练 2D 二分类 MLP，可视化决策边界、神经元激活、权重与梯度，可对比 SGD/Momentum/Adam 等优化器在相同合成数据集上的表现；另附 NumPy + Matplotlib 实验轨道，通过 CLI 生成损失曲线与边界图并导出 JSON/CSV。支持 L2 权重衰减、Dropout、训练/验证分层划分与过拟合检测。托管版经 GitHub Pages 部署，本地运行需静态服务器，Python 轨道需 Python 3.10+。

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

- 点击神经元查看激活、偏置、权重与最新 minibatch 梯度
- 四种合成数据集（XOR、同心圆、双螺旋、月牙、高斯团）可调样本量/噪声/种子
- 优化器对比实验台与 CSV 指标导出
- 手绘自定义数据集画布、L2/Dropout 正则化与过拟合实时检测

## 适用场景

- 可视化理解反向传播与决策边界的形成过程
- 在相同数据上对比不同优化器与激活函数的效果
- 教学演示过拟合与正则化（L2、Dropout）的作用
- 导出模型与实验数据做离线分析

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L4:  An interactive, open-source lab for building, training, and inspecting small neural networks—one weight, gradient, 
> L16: > **A visual-first machine-learning lab.** Train an MLP in your browser, watch its decision boundary change, inspec
> L76: |**Synthetic datasets**|XOR, concentric circles, two spirals, interleaving moons, and Gaussian blobs; controllable 

## 星数曲线

```mermaid
xychart-beta
    title "voyager67/Neural-Networks-Playground 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 6 --> 26
    line [7, 9, 17, 18, 19, 25, 25]
```

2026-12-03 7 → 2027-01-02 25（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9b3724741327` · [字段定义](../../DATASET.md)*
