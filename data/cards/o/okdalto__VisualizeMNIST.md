# okdalto/VisualizeMNIST

⭐ 601 · Processing · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/okdalto/VisualizeMNIST) · [官网](https://okdalto.github.io/VisualizeMNIST_web/) · 个人维护

**手写数字实时识别的 3D 神经网络可视化教学程序**

用 Processing 编写的 MLP 可视化程序：右半屏用鼠标绘制数字，左半屏以 3D 网格展示各层激活值，实时输出识别概率到控制台。推理代码完全自实现（自写矩阵乘法与激活函数），权重在 Python 中于 MNIST 上训练后以文本文件导出加载。需安装 Processing 与 PeasyCam 库后从源码运行；README 声明项目 2019 年完成、仅作参考保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自实现 MLP 推理（矩阵乘法与激活函数从零编写）
- 各层激活值以 3D 网格亮度呈现，支持轨道/缩放（PeasyCam）
- 权重经 Python 训练并导出为文本文件加载
- 可选绘制层间连接线（visualizeLines 选项）

## 适用场景

- 直观理解神经网络前向传播的逐层过程
- 深度学习入门教学演示
- 通过手绘数字观察数据增强对偏移鲁棒性的作用

## 场景标签

`教程课程` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L3: Draw a digit and watch a small neural network recognize it in real time, in 3D. Made with Processing.
> L13: The left half of the window shows every layer as a grid of boxes, brighter for larger values. The right half is whe
> L47: I trained the network on the MNIST dataset in Python and exported the weights as text files, which are in `Visualiz

## 星数曲线

```mermaid
xychart-beta
    title "okdalto/VisualizeMNIST 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 598 --> 601
    line [599, 600, 600]
```

2026-12-25 599 → 2027-01-02 600（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a3d9d44103b1` · [字段定义](../../DATASET.md)*
