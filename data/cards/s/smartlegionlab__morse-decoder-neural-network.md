# smartlegionlab/morse-decoder-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/smartlegionlab/morse-decoder-neural-network) · [官网](https://smartlegionlab.github.io/interactive/morse-decoder-neural-network.html) · 组织维护

**浏览器中的从零手写 MLP，实时解码摩尔斯电码按键**

纯 JavaScript 实现的独立交互式摩尔斯电码解码应用：手工实现前向传播、误差反向传播与梯度下降（mini-batch SGD/Adam），训练一个 10→16→36 的多层感知机学习 36 个摩尔斯符号（A-Z、0-9）。用户按键输入点划，网络实时给出猜测及 top-3 候选，Web Audio 合成电键音效，支持权重可视化与训练模型 JSON 导出/导入。无构建步骤、无依赖、可离线运行，通过本地静态服务器或 GitHub Pages 访问，定位为教育演示。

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

- 从零手写实现反向传播与 SGD/Adam，无任何框架
- 36 符号摩尔斯表，实时解码任意≤5 符号序列并显示 top-3 候选
- Web Audio 原生合成 dit/dah 与机械电键声
- 神经元/突触实时可视化与模型 JSON 导出导入

## 适用场景

- 在浏览器中直观观察神经网络训练与预测过程
- 教学演示反向传播与分类网络的工作机制
- 练习摩尔斯电码收发并实时验证

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L28: This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, we
> L36: - **Live decoding** - press **dot .** / **dash -** (or **A** / **S**) and watch the network guess the letter, with 
> L72: An educational demo that shows a network learning an alphabet by ear, live in the browser.

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/morse-decoder-neural-network 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `373643cacf6f` · [字段定义](../../DATASET.md)*
