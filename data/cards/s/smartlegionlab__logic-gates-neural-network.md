# smartlegionlab/logic-gates-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/smartlegionlab/logic-gates-neural-network) · [官网](https://smartlegionlab.github.io/interactive/logic-gates-neural-network.html) · 组织维护

**浏览器中的逻辑门神经网络教学演示：从零实现多层感知机**

纯 JavaScript 从零手写的多层感知机（2→3→1）交互应用，训练五个经典逻辑门（XOR/AND/OR/NAND/XNOR），完整实现前向传播、反向传播与梯度下降（SGD 带动矩或 Adam），训练到 4/4 正确自动停止并冻结权重。提供决策图可视化、JSON 模型导入导出与响应式布局。由 HTML/CSS/JS 三个文件组成，无构建步骤与包管理器，需通过本地静态服务器运行；定位为展示隐层学习 XOR 原理的教学演示。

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

- 纯 JavaScript 从零实现前向传播、反向传播与权重更新
- SGD（带动矩 0.9）与 Adam 两种优化器可选，4/4 正确自动停止
- 逐像素着色的决策图随训练实时变化
- 训练后的模型可导出/导入为 JSON 文件

## 适用场景

- 直观理解单层感知机为何学不会 XOR、隐层如何改变决策边界
- 在浏览器中交互式体验反向传播训练过程
- 将训练好的小型网络导出为 JSON 保存复用

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L17: An interactive **Boolean-Logic Neural Network** - a real multilayer perceptron (**2 → 3 → 1**) written from scratch
> L27: This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, we
> L51: then open http://localhost:8000. Any static server works (for example `npx serve` or a GitHub Pages deployment). No

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/logic-gates-neural-network 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `381e42f3b28b` · [字段定义](../../DATASET.md)*
