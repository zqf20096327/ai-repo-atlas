# deepskies/SIDDA

⭐ 10 · Jupyter Notebook · NOASSERTION · 推送 2026-09-01 · [GitHub](https://github.com/deepskies/SIDDA) · 组织维护

**面向研究者的半监督自动域适应图像分类方法库**

实现论文 2501.14048 的 SIDDA 域适应方法：训练中利用潜空间几何信息动态调整 Sinkhorn 最优传输计划的正则强度，并自动加权分类损失与域适应损失项，损失系数为可训练参数，减少超参调整。兼容 PyTorch CNN 与基于 escnn 的等变神经网络，在合成形状、天文天体、MNIST-M 与 Galaxy Zoo Evo 数据集上验证。提供训练/测试脚本、YAML 配置、校准评估脚本与复现论文图表的 notebook，数据托管于 Zenodo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练时基于 NN 潜空间几何动态调整最优传输计划，损失系数为可训练参数
- 支持 PyTorch CNN 与 escnn 等变神经网络（ENNs）
- 测试脚本输出分类报告、混淆矩阵、潜向量、ECE 与 Brier 校准指标
- 提供复现论文图 4、图 5 的 notebook，数据集发布于 Zenodo

## 适用场景

- 在分布不同的源/目标图像数据上做半监督域适应训练
- 天文图像（星系形态）分类的域偏移实验
- 复现论文中的等变神经网络域适应结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: SIDDA introduces a **semi-supervised, automatic domain adaptation method** that leverages Sinkhorn divergences to d
> L15: - **Minimal hyperparameter tuning**: SIDDA utilizes information from the NN latent space geometry to dynamically ad

## 星数曲线

```mermaid
xychart-beta
    title "deepskies/SIDDA 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-27 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `49de9f9b1f94` · [字段定义](../../DATASET.md)*
