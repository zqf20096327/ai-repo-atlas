# smartlegionlab/melody-generator-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-29 · [GitHub](https://github.com/smartlegionlab/melody-generator-neural-network) · [官网](https://smartlegionlab.github.io/interactive/melody-generator-neural-network.html) · 组织维护

**浏览器内从零实现的 GRU 旋律生成器：学习你画的动机即兴变奏**

一个纯 JavaScript、无框架依赖的独立 Web 应用：手写实现 GRU（13→24→13）的完整训练管线，包括前向传播、跨 16 步的 BPTT、交叉熵损失、梯度裁剪与动量 SGD。用户在 16×13 钢琴卷帘上绘制动机（或选 3 个预设），网络学习音符转移，96% 准确率自动冻结训练；通过 Temperature 滑块采样生成旋律，Web Audio API 离线合成声音，并提供神经元激活的可视化与调试控制台。定位为教学演示，需通过本地 HTTP 服务器运行。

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

- 从零手写 GRU 训练管线（BPTT、交叉熵+softmax、梯度裁剪、动量 SGD）
- 钢琴卷帘绘制动机作为训练数据，含 3 个预设模式
- Temperature 滑块控制生成从严格复制到即兴变化
- 训练自动在 96% 音符准确率处冻结，配损失曲线与准确率图表

## 适用场景

- 在浏览器中观察小型循环神经网络如何学习音序结构
- 绘制一段旋律动机并让网络生成即兴变奏
- 作为无框架依赖的神经网络教学演示

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L21: An interactive **Melody Generator** - a from-scratch gated recurrent neural network (**GRU 13 → 24 → 13**) in pure 
> L31: This standalone application implements a complete recurrent training pipeline by hand - the forward pass of a **GRU

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/melody-generator-neural-network 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `91a3d838fa33` · [字段定义](../../DATASET.md)*
