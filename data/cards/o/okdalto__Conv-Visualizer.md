# okdalto/Conv-Visualizer

⭐ 496 · Processing · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/okdalto/Conv-Visualizer) · [官网](https://okdalto.github.io/en/neural-network-visualization/) · 个人维护

**逐层 3D 动画演示 CNN 识别手写数字的教育可视化工具**

基于 Processing 与 OpenGL instancing 的 CNN 推理可视化项目：用户在一个窗口手写数字，另一窗口逐层播放网络推理过程——卷积滤波器滑动、特征图展开为向量、全连接层逐行计算，直至 softmax 输出。推理（矩阵乘法、卷积、ReLU、softmax）用 Processing 从零实现，训练在 PyTorch 完成后以文本文件加载权重。双 sketch 通过 OSC/UDP 通信，可跨两台电脑运行。需要 OpenGL 4，macOS 支持未确认。曾于 2024 年在 Design Korea 展出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐层 3D 动画展示卷积、reshape、全连接与 softmax 全过程
- 推理代码从矩阵乘法起自行实现，并与 PyTorch 结果核对
- 双 sketch 经 OSC/UDP 通信，支持跨两台电脑运行
- OpenGL instancing 单次调用绘制整个张量

## 适用场景

- 直观理解 CNN 每一层在手写数字识别中的计算过程
- 深度学习教学或展览中的可视化演示
- 配合《Deep Learning from Scratch》学习卷积与全连接运算

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L15: You draw a digit in one window. The other window plays the network's inference on it, one layer after another: filt
> L66: - **Inference from scratch.** Matrix multiplication, convolution, ReLU and softmax are written in Processing (`Tens

## 星数曲线

```mermaid
xychart-beta
    title "okdalto/Conv-Visualizer 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 492 --> 496
    line [493, 494, 495, 495]
```

2026-12-25 493 → 2027-01-02 495（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `315961562bf0` · [字段定义](../../DATASET.md)*
