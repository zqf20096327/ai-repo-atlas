# borealisalastor-byte/ai-vision-lab

⭐ 91 · Python · 推送 2026-12-08 · [GitHub](https://github.com/borealisalastor-byte/ai-vision-lab) · [官网](https://borealisalastor-byte.github.io/ai-vision-lab/) · 个人维护 · 中文 README

**Fashion-MNIST 服装分类基准：CNN 对比三个经典 ML 基线**

可运行的深度学习入门项目，在 Fashion-MNIST 数据集上以同一数据划分与统一评测协议，比较逻辑回归、线性 SVM、随机森林三个经典基线与从零构建的 CNN，产出训练曲线、混淆矩阵、逐类 F1、错分样本网格与推理示例。提供集中配置、固定随机种子与训练回调（checkpoint/早停/LR 衰减），支持 `python run_all.py` 一键复现全流程，也可分阶段运行 EDA、训练与预测；导出的 .keras 模型可直接预测外部 28×28 灰度图。面向学习与复现分类基准的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一协议下 CNN 与三个经典 ML 基线端到端对比
- python run_all.py 一键复现 EDA/训练/评测/绘图全流程
- 固定随机种子与回调机制，产出完整评测产物（metrics JSON、混淆矩阵、错分网格）
- 导出的 .keras 模型可预测外部 28×28 灰度图

## 适用场景

- 学习 CNN 与经典机器学习基线在图像分类上的完整对比流程
- 复现 Fashion-MNIST 分类基准结果并引用其结果表
- 对服装图片做分类预测并查看逐类误差分析

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L5: A runnable deep-learning starter project on the **Fashion-MNIST** dataset that compares **logistic regression, linea
> L12: - **One-command reproduction**: `python run_all.py` runs EDA, baseline training, CNN training, evaluation and plott

## 星数曲线

```mermaid
xychart-beta
    title "borealisalastor-byte/ai-vision-lab 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-07 26 → 2026-12-08 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6c73fec40c68` · [字段定义](../../DATASET.md)*
