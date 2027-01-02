# erdogant/bnlearn

⭐ 650 · Jupyter Notebook · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/erdogant/bnlearn) · [官网](https://erdogant.github.io/bnlearn) · 个人维护

**基于贝叶斯网络的因果发现 Python 库**

用于因果发现的 Python 包：从数据学习贝叶斯网络结构（打分搜索、约束搜索、混合搜索、树方法、LiNGAM 等），估计参数（概率表/线性高斯/条件高斯），支持精确推断与采样推断、do-演算反事实问答、预测与合成数据生成，并包含缺失值填补、边强度检验、交叉验证、网络比较与图可视化。支持离散、连续和混合数据并自动检测类型；需 Python 3.12+，通过 pip/uv/conda 安装。README 提示学习到的网络不构成因果证明，需结合领域知识与自举检验。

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

- 结构学习/参数学习/推断/采样全流程函数集
- do-演算回答 what-if 与反事实问题
- 离散、连续、混合数据支持且自动检测类型
- 支持导出 BIF/NET 以配合 R、Hugin、GeNIe

## 适用场景

- 从观测数据学习变量间的因果网络结构
- 对干预效果做 what-if 概率问答
- 基于学到的网络生成合成数据
- 填补缺失值并做网络交叉验证比较

## 场景标签

 · 领域:机器学习/因果推断

## 证据(README 行号)

> L29: ``bnlearn`` is a Python package for causal discovery with Bayesian networks. It learns which variables influence ea
> L37: |Your data|[Structure learning][sl]|[Parameter learning][pl]|[Inference][inf]|[Do-calculus (what if)][do]|[Predict]
> L102: |[Learn the structure][sl]|`structure_learning.fit` `structural_em` `tiers2blacklist`|

## 星数曲线

```mermaid
xychart-beta
    title "erdogant/bnlearn 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-31", "2027-01-02"]
    y-axis "stars" 647 --> 651
    line [649, 648, 649, 650, 650]
```

2026-12-03 649 → 2027-01-02 650（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2278f2deac1e` · [字段定义](../../DATASET.md)*
