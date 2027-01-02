# soda-inria/tabicl

⭐ 1,568 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/soda-inria/tabicl) · [官网](https://tabicl.readthedocs.io/en/latest/) · 组织维护

**面向表格数据分类/回归的开源表格基础模型库**

TabICLv2/TabICL 是表格基础模型的官方实现（ICML 2025/2026），通过在数百万合成数据集上预训练的 Transformer 以单次前向传播完成 fit 与 predict，无需超参数调优即支持表格分类与回归，另有零样本时间序列预测、SHAP 可解释性与单数据集微调路径。以 pip 包发布，兼容 scikit-learn 接口；大规模数据依赖 GPU 与 CPU/磁盘 offloading，预训练代码（含合成数据生成）随库开放。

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

- 单次前向传播联合完成 fit 与 predict，支持 KV 缓存加速重复推理
- 提供分类、回归、零样本时间序列预测三类估计器，兼容 scikit-learn
- 开放预训练代码与三阶段训练脚本（含合成先验数据在线生成）
- 内置分类编码、缺失值处理、离线值检测等预处理，集成 SHAP

## 适用场景

- 对表格数据做免调参的分类或回归预测
- 零样本预测时间序列
- 在单个重要数据集上微调预训练检查点
- 复现或开展表格基础模型的预训练实验

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: # TabICLv2: An open tabular foundation model
> L12: TabICLv2 is a competitive model for tabular classification and regression
> L265: TabICL is a tabular foundation model (like TabPFN).

## 星数曲线

```mermaid
xychart-beta
    title "soda-inria/tabicl 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1518 --> 1572
    line [1522, 1524, 1526, 1527, 1532, 1535, 1541, 1543, 1545, 1547, 1549, 1550, 1552, 1556, 1557, 1561, 1562, 1563, 1567, 1568, 1568]
```

2026-12-03 1,522 → 2027-01-02 1,568（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3be1caeed26f` · [字段定义](../../DATASET.md)*
