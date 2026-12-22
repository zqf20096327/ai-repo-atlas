# alidi24/deep-learning-fault-diagnosis

⭐ 12 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/alidi24/deep-learning-fault-diagnosis) · 个人维护

**风电传动链轴承故障的 PCA-CNN 分类模型实现**

实现 Dibaj 等人 2023 年论文提出的故障检测方法：对 5-MW NREL 参考传动链高保真模型，先以 PCA 降维提取特征，再用 CNN 分类振动时序数据，识别主轴承、低速轴行星轴承与高速轴轴承故障；输入取自检测精度最高的 A1A、A3A 两传感器时序。基于 PyTorch Lightning 构建，数据集托管于 Zenodo 与 Hugging Face，经 Poetry 管理依赖，提供训练脚本并保存检查点与测试混淆矩阵。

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

- PCA 降维与 CNN 分类组合的故障检测流程
- 覆盖主轴承、低速轴行星轴承、高速轴轴承多类故障
- 基于 PyTorch Lightning，含检查点与早停回调
- 数据集固定 Hugging Face Hub commit 以保证可复现

## 适用场景

- 对风电机组传动链轴承振动数据做多类故障分类
- 复现论文中的多测点故障检测方法
- 在三种环境条件下分析振动故障检测效果

## 场景标签

 · 领域:工业设备故障诊断/深度学习

## 证据(README 行号)

> L13: This project implements a combined Principal Component Analysis (PCA) and Convolutional Neural Network (CNN) approa
> L47: - CNN-based fault classification

## 星数曲线

```mermaid
xychart-beta
    title "alidi24/deep-learning-fault-diagnosis 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-18 11 → 2026-12-22 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bf6bf12ed4ce` · [字段定义](../../DATASET.md)*
