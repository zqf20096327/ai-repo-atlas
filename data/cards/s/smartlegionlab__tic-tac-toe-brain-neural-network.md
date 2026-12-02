# smartlegionlab/tic-tac-toe-brain-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/smartlegionlab/tic-tac-toe-brain-neural-network) · [官网](https://smartlegionlab.github.io/interactive/tic-tac-toe-brain-neural-network.html) · 组织维护

**浏览器中的井字棋策略神经网络教学演示**

纯 JavaScript 从零实现的井字棋决策应用：手工编写前向传播、反向传播与 SGD/Adam 权重更新，训练一个 27→48→32→9 的多层感知器；训练数据由 minimax 求解器对约 4,400 个非终局局面标注最优走法分布。训练完成后网络可阻挡双三并至少保持平局。提供实时神经元可视化、调试控制台、Fast Learn 一键训练与 JSON 模型导入导出。以静态网页形式运行，需本地 HTTP 服务器，无构建步骤。定位为教学演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 JavaScript 从零实现 MLP 与反向传播，无框架依赖
- minimax 求解器标注约 4,400 个局面的最优策略
- 实时可视化神经元、突触权重与走法排序
- 训练后模型支持 JSON 导出/导入

## 适用场景

- 直观演示策略网络如何从监督数据学会最优决策
- 教学中展示反向传播与梯度下降的训练过程
- 离线运行的无依赖神经网络教学示例

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L19: An interactive **Tic-Tac-Toe Brain** - a from-scratch multilayer perceptron (**27 → 48 → 32 → 9**) in pure JavaScri
> L29: This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, we

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/tic-tac-toe-brain-neural-network 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `9bd7359b8e46` · [字段定义](../../DATASET.md)*
