# smartlegionlab/x-o-recognition-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/smartlegionlab/x-o-recognition-neural-network) · [官网](https://smartlegionlab.github.io/interactive/x-o-recognition-neural-network.html) · 组织维护

**浏览器内手写 X/O 识别的教学演示神经网络**

用纯 JavaScript 从零实现的 64→12→2 多层感知机，在浏览器中现场训练识别 X 与 O 字母：手写前向传播、误差反向传播与梯度下降更新权重，无框架依赖。用户在 8×8 网格上手绘字母添加样本，每笔触发带置信度的实时预测，界面可视化神经元激活、权重与损失曲线，支持将训练后的模型导出/导入为 JSON。定位为教育演示，需通过本地 HTTP 服务器运行。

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

- 从零实现的 64→12→2 多层感知机（sigmoid 激活、反向传播、梯度下降）
- 每笔手绘触发带置信度百分比的实时预测
- 神经元激活、权重厚度与损失曲线的实时可视化
- 训练后的模型可导出/导入 JSON 文件

## 适用场景

- 直观观察神经网络训练过程中权重与损失的变化
- 学习反向传播与梯度下降的实现细节
- 离线环境下演示模式识别的基本原理

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L17: An interactive **X / O Shape Recognition** demo - a real multilayer perceptron (**64 → 12 → 2**) written from scrat
> L27: This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, we

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/x-o-recognition-neural-network 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `97ed876a942e` · [字段定义](../../DATASET.md)*
