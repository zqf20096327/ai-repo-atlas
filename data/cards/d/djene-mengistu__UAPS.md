# djene-mengistu/UAPS

⭐ 14 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/djene-mengistu/UAPS) · 个人维护

**半监督工业缺陷分割的研究代码库：不确定性引导的伪标签训练**

论文《Computers in Industry》(2023) 的官方实现：用共享编码器加多解码器结构，对编码器特征施加不同扰动得到多路预测，经动态混合生成未标注样本的伪标签，并以 KL 散度估计预测分歧作为不确定性信号指导监督与正则化。面向需要像素级标注但标注成本高的工业缺陷分割场景，在 NEU-Seg、DAGM、Magnetic Tiles、KolektorSDD2 四个公开数据集上评估。训练通过各数据集目录下的脚本配置，评估使用测试 notebook；README 未提供环境版本、预处理命令与 checkpoint 下载链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多解码器预测的随机权重动态混合生成伪标签
- KL 散度估计预测分歧作为不确定性信号
- 基于 U-Net 的共享编码器加特征扰动模块
- 在 NEU-Seg、DAGM、Magnetic Tiles、KolektorSDD2 上验证

## 适用场景

- 在少量标注图像下训练钢材表面缺陷分割模型
- 复现论文的半监督分割实验与消融分析
- 对工业光学检测图像生成伪标签并评估不确定性图

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # UAPS: Uncertainty-Aware and Dynamically-Mixed Pseudo-Labels for Semi-Supervised Defect Segmentation
> L15: UAPS employs a **shared encoder with multiple decoders**. Different perturbations of the encoder features produce d
> L24: - **Experimental validation:** evaluates the method on NEU-Seg, DAGM, Magnetic Tiles, and KolektorSDD2, with ablati

## 星数曲线

```mermaid
xychart-beta
    title "djene-mengistu/UAPS 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ac5d0535e67f` · [字段定义](../../DATASET.md)*
