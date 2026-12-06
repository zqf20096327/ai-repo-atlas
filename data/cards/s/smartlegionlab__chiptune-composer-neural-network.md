# smartlegionlab/chiptune-composer-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-29 · [GitHub](https://github.com/smartlegionlab/chiptune-composer-neural-network) · [官网](https://smartlegionlab.github.io/interactive/chiptune-composer-neural-network.html) · 组织维护

**纯 JavaScript 从零实现的 MLP 驱动 8-bit chiptune 浏览器作曲应用**

一个独立的浏览器端交互式 8-bit chiptune 作曲应用，核心为纯 JavaScript 从零手写的多层感知机（前向传播、反向传播、带动量的 mini-batch SGD），不依赖任何框架与音频采样，音符经 Web Audio API 实时合成。主 MLP 预测下一音高类与节奏，另有和弦网络学习小调和弦进行；歌曲按前奏/主歌/副歌/桥段/尾声结构编排，每 4 小节以 V7-i 收束。支持 Note Pad 录制旋律作为训练样本、JSON 导入导出模型、录制 .wav 下载与自动播放列表（上限 3 条）。需经本地 HTTP 服务器运行，双击 HTML 无法工作；面向想观察神经网络实时学习与音乐生成过程的使用者。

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

- 纯 JavaScript 从零实现 MLP 训练管线（sigmoid、反向传播、mini-batch SGD）
- 双网络架构：旋律/节奏 MLP 与 7 类和弦功能分类器
- Note Pad 录制旋律作为训练样本，实时教授网络个人风格
- 模型 JSON 导出/导入与 .wav 录制下载

## 适用场景

- 在浏览器中交互式生成 8-bit 风格乐曲并下载 .wav
- 通过录制自己的旋律训练网络学习个人风格
- 观察神经网络训练与实时可视化学习过程

## 场景标签

 · 领域:音乐生成/机器学习教学演示

## 证据(README 行号)

> L16: An interactive **8-bit chiptune composer** driven by a from-scratch MLP plus a trainable harmony net, written **in 
> L28: This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, we

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/chiptune-composer-neural-network 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-06"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-06 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `1c7aa89404a5` · [字段定义](../../DATASET.md)*
