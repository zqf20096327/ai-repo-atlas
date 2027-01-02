# pavlin-policar/openTSNE

⭐ 1,636 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/pavlin-policar/openTSNE) · [官网](https://opentsne.rtfd.io) · 个人维护

**为高维数据可视化提供模块化并行 t-SNE 降维的 Python 库**

openTSNE 是 t-SNE 降维算法的模块化 Python 实现，用于高维数据集的可视化嵌入。内置三种高效实现（Barnes-Hut、FIt-SNE、H²），默认少于 1 万点用 Barnes-Hut、更多点用 FIt-SNE，可扩展至百万级数据点；支持向已有嵌入添加新数据点，并提供改善全局对齐的多尺度核技巧等。通过 conda-forge 或 PyPI 安装，源码安装需 C/C++ 编译器与 Rust 工具链，多线程利用依赖 OpenMP，可选装 FFTW3 提升性能。BSD-3-Clause 许可。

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

- 三种 t-SNE 实现（Barnes-Hut/FIt-SNE/H²）按数据规模自动选择
- 支持向已有嵌入添加新数据点
- 可扩展至百万级数据点
- conda-forge 与 PyPI 双渠道安装

## 适用场景

- 对单细胞转录组数据做 t-SNE 可视化
- 高维特征降维后绘图探索数据结构
- 将新样本映射到已训练的 t-SNE 嵌入空间
- 大规模数据集（百万级点）的嵌入计算

## 场景标签

 · 领域:机器学习/数据可视化

## 证据(README 行号)

> L5: openTSNE is a modular Python implementation of t-Distributed Stochasitc Neighbor Embedding (t-SNE) [1]_, a popular d
> L110: openTSNE implements three efficient algorithms for t-SNE. Please consider citing the original authors of the algor

## 星数曲线

```mermaid
xychart-beta
    title "pavlin-policar/openTSNE 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1625 --> 1637
    line [1626, 1627, 1626, 1627, 1629, 1633, 1636, 1636]
```

2026-12-03 1,626 → 2027-01-02 1,636（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2308b05cbff6` · [字段定义](../../DATASET.md)*
