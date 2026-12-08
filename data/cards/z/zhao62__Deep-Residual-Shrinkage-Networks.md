# zhao62/Deep-Residual-Shrinkage-Networks

⭐ 505 · Python · 推送 2026-12-05 · [GitHub](https://github.com/zhao62/Deep-Residual-Shrinkage-Networks) · [官网](https://zhao62.github.io/Deep-Residual-Shrinkage-Networks/) · 个人维护 · 中文 README

**故障诊断用 DRSN 论文的官方代码实现与全文链接**

论文《Deep Residual Shrinkage Networks for Fault Diagnosis》（IEEE TII 2020）的官方代码仓库：提供 2D 与 1D DRSN 的 TFLearn 实现及 Keras 实现，网络在残差单元中嵌入可训练软阈值与注意力子网络，面向含噪振动信号的旋转机械故障诊断。README 附论文免费 PDF、DOI、机制视频讲解、引用条目，以及该网络被应用/扩展的 26 篇文献列表。代码基于 TensorFlow 1.0.1 / TFLearn 0.3.2 / Keras 2.2.1，未给出安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DRSN_TFLearn.py：2D DRSN 的 TensorFlow/TFLearn 实现
- DRSN_1D_TFLearn.rar：1D 振动与时序信号实现
- DRSN_Keras.py：Keras 2.2.1 实现（README 注明可能存在兼容问题）
- 提供论文免费作者稿 PDF、机制讲解视频与引用 BibTeX

## 适用场景

- 复现论文中振动信号故障诊断的实验
- 为含噪一维时序/振动信号搭建诊断模型
- 查阅 DRSN 在图像、语音、雷达等领域的后续应用文献

## 场景标签

 · 领域:工业智能/信号处理

## 证据(README 行号)

> L22: The **Deep Residual Shrinkage Network (DRSN)** is a noise-robust variant of ResNet that embeds trainable soft thres
> L24: * `DRSN_TFLearn.py`: TensorFlow 1.0.1 / TFLearn 0.3.2 implementation of 2D DRSN *(recommended for usage)*.

## 星数曲线

```mermaid
xychart-beta
    title "zhao62/Deep-Residual-Shrinkage-Networks 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-08"]
    y-axis "stars" 504 --> 506
    line [505, 505]
```

2026-12-05 505 → 2026-12-08 505（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2b7429472f79` · [字段定义](../../DATASET.md)*
