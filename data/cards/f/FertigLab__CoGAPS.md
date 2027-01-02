# FertigLab/CoGAPS

⭐ 73 · C++ · BSD-3-Clause · 推送 2026-12-09 · [GitHub](https://github.com/FertigLab/CoGAPS) · [官网](https://www.bioconductor.org/packages/release/bioc/html/CoGAPS.html) · 组织维护

**生物信息研究者的贝叶斯矩阵分解基因集分析 R 包**

CoGAPS（Coordinated Gene Activity in Pattern Sets）实现贝叶斯 MCMC 矩阵分解算法 GAPS，并将其与基因集统计方法结合以推断生物过程活性；可对任意数据做稀疏矩阵分解，数据为生物分子时用于基因集分析。通过 Bioconductor 或 GitHub 安装为 R 包，同时提供 nextflow 流水线封装，支持 docker 容器（ghcr.io 镜像）批量处理 rds/h5ad 文件，CLI 参数覆盖模式数、迭代次数、内存/CPU 上限等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 贝叶斯 MCMC 矩阵分解算法 GAPS 的 R 实现
- 与基因集统计方法结合推断生物过程活性
- nextflow 流水线封装，支持 docker 容器运行
- 读取 .rds 与 .h5ad 输入文件

## 适用场景

- 对单细胞 RNA 测序数据做稀疏矩阵分解
- 基因集层面的生物过程活性分析
- 用 nextflow 批量处理文件夹中的多组学数据文件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: Coordinated Gene Activity in Pattern Sets (CoGAPS) implements a Bayesian MCMC matrix factorization algorithm, GAPS, 
> L31: # Run as nextflow pipeline
> L32: The example below will attempt running CoGAPS with number of patterns 3 and 4 on every `.rds` and `.h5ad` file in t

## 星数曲线

```mermaid
xychart-beta
    title "FertigLab/CoGAPS 星数(近 3 点)"
    x-axis ["2026-12-03", "2027-01-01", "2027-01-02"]
    y-axis "stars" 72 --> 75
    line [74, 73, 73]
```

2026-12-03 74 → 2027-01-02 73（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `322276b4ec81` · [字段定义](../../DATASET.md)*
