# smartlegionlab/digit-recognition-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/smartlegionlab/digit-recognition-neural-network) · [官网](https://smartlegionlab.github.io/interactive/digit-recognition-neural-network.html) · 组织维护

**纯 JavaScript 从零实现的浏览器手写数字识别教学演示**

一个纯 JavaScript 的交互式手写数字识别演示：多层感知机（144→24→10，sigmoid 激活、MSE 损失、带动量的小批量 SGD）的前向传播、反向传播与权重更新全部手工实现，无任何机器学习库依赖。用户用鼠标/手指/触控笔在 12×12 灰度网格上画数字 0-9 并标注，或用 Auto-gen 生成手写风格样本，训练过程实时可视化，训练好的模型可导出/导入为 JSON。定位为教学演示，属 Smart Legion Lab 八个独立神经网络上手项目之一。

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

- 从零手写完整训练管线：前向传播、反向传播、带动量的小批量 SGD
- Auto-gen 生成手写风格样本（随机旋转/缩放/剪切/抖动，250 个样本）
- 训练过程实时可视化：神经元激活脉冲与连线重塑，输出置信度
- 模型以 JSON 导出/导入持久化；无构建步骤、无包管理器、无需联网

## 适用场景

- 直观学习反向传播与梯度下降的工作机制
- 在浏览器中现场演示神经网络如何学会识别手写数字
- 作为神经网络上手教学系列项目之一配合学习

## 场景标签

`OCR` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L18: An interactive **Handwritten-Digit Recognition** demo - a from-scratch multilayer perceptron (**144 → 24 → 10**) in
> L28: This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, we
> L69: An educational demo that shows a small dense network learning to read your handwriting, live in the browser.

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/digit-recognition-neural-network 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d4c6e006c4dc` · [字段定义](../../DATASET.md)*
