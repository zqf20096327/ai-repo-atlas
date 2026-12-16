# graph-part/graph-part

⭐ 37 · Jupyter Notebook · BSD-3-Clause · 推送 2026-12-13 · [GitHub](https://github.com/graph-part/graph-part) · [官网](https://pypi.org/project/graph-part/) · 组织维护

**为生物序列 ML 数据集生成低同源性划分的 Python 工具**

GraphPart 是一个 Python 包与命令行工具，为生物序列数据集生成训练/测试划分或交叉验证折：基于 Needleman-Wunsch（EMBOSS needleall）或 MMseqs2 比对计算序列同源性，保证不同分区之间同源性最低，同时按标签平衡分区。支持 precomputed 模式接入自定义相似度，输入 FASTA 自定义头格式，输出分区分配 CSV。安装需先装 EMBOSS（或 MMseqs2）外部依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 种比对模式：needle、mmseqs2、precomputed、mmseqs2needle
- 按标签平衡分区并支持保留优先级
- 提供 CLI 与 Python API（含 tutorial notebook）
- 支持核苷酸与蛋白质序列

## 适用场景

- 为蛋白质/核酸序列数据生成无同源泄漏的训练测试集
- 构建交叉验证折并按类别标签平衡
- 接入自算的成对相似度矩阵做分区

## 场景标签

 · 领域:生物信息学/机器学习数据准备

## 证据(README 行号)

> L10: Graph-Part is a Python package for generating partitions (i.e. train-test splits, or splits for cross-validation) o
> L16: GraphPart relies on needleall from the EMBOSS package for Needleman-Wunsch alignments of sequences. Please refer to

## 星数曲线

```mermaid
xychart-beta
    title "graph-part/graph-part 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-14 37 → 2026-12-16 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `361ab672d3de` · [字段定义](../../DATASET.md)*
