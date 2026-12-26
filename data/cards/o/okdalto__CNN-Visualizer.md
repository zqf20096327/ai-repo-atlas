# okdalto/CNN-Visualizer

⭐ 174 · Processing · LGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/okdalto/CNN-Visualizer) · [官网](https://okdalto.github.io/en/neural-network-visualization/) · 个人维护

**手绘数字并 3D 观看 CNN 各层同时处理的教学可视化程序**

单个 Processing sketch：用户在方块内手绘数字，网络（4 层卷积 + 2 层全连接）的所有层同屏在 3D 场景中随绘制实时更新。权重由作者在 PyTorch 中训练后以文本文件存于 conv/data，sketch 加载权重并在本地自行运行卷积（Conv2D.pde）与全连接（MLP.pde）计算，其他类负责将张量绘制为方块并在层间移动滤波器。面向 CNN 教学/演示，需安装 Processing 与 PeasyCam 库，LGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 全部层同屏 3D 显示，边画边实时更新
- 四层卷积（3×3 卷积核、ReLU）加两层全连接的网络结构
- PyTorch 训练权重以文本文件加载，sketch 内自行运行网络
- 提供系列项目表（VisualizeMNIST / Conv-Visualizer / GPT-Visualizer）

## 适用场景

- 教学中演示 CNN 各层对输入的处理过程
- 交互式理解卷积核与张量在层间的流动
- 深度学习入门的课堂或自学科普演示

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Draw a digit and watch a convolutional neural network (CNN) process it in 3D, in a single Processing sketch.
> L13: All layers are on screen at once and update while you draw. The network has four convolutional layers and two fully
> L53: I trained the network in PyTorch and saved the weights and biases as text files, which are in `conv/data`. The sket

## 星数曲线

```mermaid
xychart-beta
    title "okdalto/CNN-Visualizer 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 173 --> 175
    line [174, 174]
```

2026-12-25 174 → 2026-12-26 174（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `124455ce1f3d` · [字段定义](../../DATASET.md)*
