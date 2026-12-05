# zhao62/Deep-Residual-Shrinkage-Networks

⭐ 505 · Python · 推送 2026-12-04 · [GitHub](https://github.com/zhao62/Deep-Residual-Shrinkage-Networks) · [官网](https://zhao62.github.io/Deep-Residual-Shrinkage-Networks/) · 个人维护 · 中文 README

**论文官方代码：噪声鲁棒残差网络用于故障诊断**

DRSN 论文（IEEE TII 2020）的作者手稿与官方实现仓库。DRSN 是 ResNet 的噪声鲁棒变体，在残差单元中嵌入可训练软阈值与注意力子网络，无需人工信号处理经验即可自适应学习逐样本阈值。仓库提供 TensorFlow/TFLearn 的 2D 与 1D 实现及 Keras 版本（注明可能存在兼容性问题），另附机制讲解视频、论文全文下载链接与 30 条应用文献列表。面向机械振动信号故障诊断研究者。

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

- TFLearn 0.3.2 的 2D DRSN 实现（作者推荐）
- 1D 实现支持振动与时序信号（rar 压缩包）
- 残差单元内嵌可训练软阈值与注意力子网络
- 附机制讲解视频与论文免费全文链接

## 适用场景

- 旋转机械振动信号的故障诊断建模
- 含强背景噪声的时序信号分类实验
- 复现或扩展 DRSN 相关研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L22: The **Deep Residual Shrinkage Network (DRSN)** is a noise-robust variant of ResNet that embeds trainable soft thres
> L24: * `DRSN_TFLearn.py`: TensorFlow 1.0.1 / TFLearn 0.3.2 implementation of 2D DRSN *(recommended for usage)*.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `be8228f432bb` · [字段定义](../../DATASET.md)*
