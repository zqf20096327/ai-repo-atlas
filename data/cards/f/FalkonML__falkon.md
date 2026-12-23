# FalkonML/falkon

⭐ 205 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/FalkonML/falkon) · [官网](https://falkonml.github.io/falkon/) · 组织维护

**面向千万级数据的核岭回归求解库（PyTorch）**

Falkon 算法的 Python 实现，用于大规模近似核岭回归，针对数千万点以上的数据集做扩展优化；通过 Nyström 近似避免显式计算完整核矩阵，用预条件共轭梯度在少数迭代内收敛，仅需 3 个超参数（中心数 M、惩罚项、核函数）。API 风格与 sklearn 相似，含 hopt 模块做基于梯度的超参数调优。安装依赖 PyTorch，旧版本（0.10.0 前）需额外编译步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Nyström 近似核岭回归，避免显式计算完整核矩阵
- 支持千万级以上数据点，多 GPU（CUDA extras）
- falkon.hopt 提供基于梯度的超参数优化
- sklearn 风格 API

## 适用场景

- 在数千万样本上训练核岭回归模型
- 对核方法模型做自动超参数调优
- 接入现有 sklearn 流水线做大规模核方法建模

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Python implementation of the Falkon algorithm for large-scale, approximate kernel ridge regression.
> L5: The code is optimized for scalability to large datasets with tens of millions of points and beyond.
> L31:  - Please install PyTorch first.

## 星数曲线

```mermaid
xychart-beta
    title "FalkonML/falkon 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-06", "2026-12-22", "2026-12-23"]
    y-axis "stars" 202 --> 206
    line [203, 204, 205, 205]
```

2026-11-24 203 → 2026-12-23 205（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6d50d016f047` · [字段定义](../../DATASET.md)*
