# zhao62/Deep-Residual-Shrinkage-Networks

⭐ 506 · Python · 推送 2026-12-08 · [GitHub](https://github.com/zhao62/Deep-Residual-Shrinkage-Networks) · [官网](https://zhao62.github.io/Deep-Residual-Shrinkage-Networks/) · 组织维护 · 中文 README

**面向故障诊断的噪声鲁棒残差收缩网络（DRSN）论文与实现**

DRSN 论文（IEEE TII 2020）的官方代码与免费作者手稿仓库：在 ResNet 残差单元中嵌入可训练软阈值与注意力子网络，自动为每个样本学习去噪阈值，面向含强噪声的旋转机械振动信号故障诊断。提供 TFLearn 2D/1D 实现与 Keras 实现，附机制讲解视频；README 另列出课题组后续研究与 24 篇应用文献。代码基于 TensorFlow 1.x/TFLearn 0.3.2，Keras 版本注明可能有兼容性问题。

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

- 可训练软阈值与注意力子网络嵌入残差单元，自动学习样本特定阈值
- 提供 TFLearn 2D/1D 与 Keras 三套实现文件
- 1D 版本支持振动信号与时序信号输入
- 附 DRSN 机制讲解视频与免费作者手稿

## 适用场景

- 旋转机械振动信号的故障诊断分类
- 含强噪声背景的时序信号特征学习
- 复现论文并在此基础上开发改进网络

## 场景标签

 · 领域:工业诊断/机器学习模型

## 证据(README 行号)

> L23: The **Deep Residual Shrinkage Network (DRSN)** is a noise-robust variant of ResNet that embeds trainable soft thres
> L25: * `DRSN_TFLearn.py`: TensorFlow 1.0.1 / TFLearn 0.3.2 implementation of 2D DRSN *(recommended for usage)*.

## 星数曲线

```mermaid
xychart-beta
    title "zhao62/Deep-Residual-Shrinkage-Networks 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-26", "2026-12-28"]
    y-axis "stars" 504 --> 507
    line [505, 506, 506]
```

2026-12-05 505 → 2026-12-28 506（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `33d1ebdb6e5c` · [字段定义](../../DATASET.md)*
