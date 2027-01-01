# ocbe-uio/imml

⭐ 42 · Python · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/ocbe-uio/imml) · [官网](https://imml.readthedocs.io) · 组织维护

**面向研究者的不完整多模态数据机器学习 Python 库**

iMML 是一个 Python 包，用于整合、处理和分析不完整的多模态数据集，提供 25 种以上方法的统一接口，缺失可发生在模态级或特征值级，也适用于完整数据。兼容常用机器学习工具，支持研究者贡献新方法。通过 pip/uv 安装，部分功能依赖可选依赖。附论文（Nat Commun）与文档站点，BSD 3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 种以上不完整多模态方法的统一接口（MOFA 分解、NEMO 聚类等）
- 支持模态级与特征值级两类缺失，也可用于完整数据
- 提供 Amputer 工具模拟缺失多模态数据用于评估
- BSD 3-Clause 许可，配套 Read the Docs 文档与论文

## 适用场景

- 整合含缺失模态的多模态研究数据并做聚类
- 用 MOFA 从多模态数据中提取联合信息
- 模拟缺失数据以评估多模态算法

## 场景标签

`多模态` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  A Python package for integrating, processing, and analyzing incomplete multi-modal datasets.
> L43: - **Coverage**: More than 25 methods for integrating, processing, and analyzing incomplete multi-modal
> L90: labels = NEMO().fit_predict(Xs)

## 星数曲线

```mermaid
xychart-beta
    title "ocbe-uio/imml 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-21", "2026-12-26", "2027-01-01"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 40, 41, 42, 42]
```

2026-12-03 37 → 2027-01-01 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a391543881f0` · [字段定义](../../DATASET.md)*
