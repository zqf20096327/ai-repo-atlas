# JuliaML/MLDatasets.jl

⭐ 238 · Julia · MIT · 推送 2026-12-25 · [GitHub](https://github.com/JuliaML/MLDatasets.jl) · [官网](https://juliaml.github.io/MLDatasets.jl/stable)

**Julia 机器学习基准数据集的统一访问接口包**

JuliaML 生态下的社区项目，为常用机器学习基准数据集提供统一访问接口，专注数据集的下载、解压与读取；数据处理与可视化功能仅在数据集特有需求时提供。构建于 DataDeps.jl 之上，通过 Julia 原生包管理器安装，数据集按图、文本、视觉、杂项等类别组织（含 Cora、MNIST、CIFAR10 等），欢迎通过 PR 贡献新数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口下载、解压、访问常见 ML 基准数据集
- 数据集按 Graphs/Misc/Text/Vision 分类组织
- 基于 DataDeps.jl 构建数据获取机制

## 适用场景

- 在 Julia 中加载 MNIST、CIFAR10 等基准数据集做实验
- 读取 Cora、PubMed 等图结构数据集
- 为机器学习课程或基准测试获取标准数据

## 场景标签

 · 领域:机器学习/数据集工具

## 证据(README 行号)

> L7: This package represents a community effort to provide a common interface for accessing common Machine Learning datas
> L8: In contrast to other data-related Julia packages, the focus of MLDatasets.jl is specifically on downloading, unpacki

## 星数曲线

```mermaid
xychart-beta
    title "JuliaML/MLDatasets.jl 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-13", "2027-01-01"]
    y-axis "stars" 237 --> 240
    line [239, 238, 238]
```

2026-12-02 239 → 2027-01-01 238（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fce8de09c1a5` · [字段定义](../../DATASET.md)*
