# cgoliver/rnaglib

⭐ 48 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/cgoliver/rnaglib) · [官网](https://rnaglib.org) · 组织维护

**面向研究者的 RNA 结构深度学习 Python 工具包**

用于研究 RNA 2.5D 和 3D 结构的 Python 包，功能覆盖数据自动加载、分析、可视化、ML 模型构建与基准测试。托管带二级结构、碱基对几何分类、蛋白/小分子结合等注释的 RNA 图数据，提供七个生物学相关任务的现成基准数据集，用户可通过 Task/Representation/Model 三组件训练和评估自定义模型，数据集可从 Zenodo 下载或由命令行工具获取。README 注明非标准残基的注释暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供七个生物学任务的现成 ML 基准数据集
- Task/Representation/Model 三组件构成训练评估流程，内置 PyG 基础模型
- 按 PDB ID 获取带 networkx 图属性的 RNA 注释数据
- 提供 2.5D 图可视化与图编辑距离比较功能

## 适用场景

- 在 RNA 3D 结构任务上训练和基准测试 ML 模型
- 按 PDB ID 获取带注释的 RNA 结构图进行分析
- 将自有 PDB 结构转换为 2.5D 图做注释与比较

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L8: `RNAglib` is a Python package for studying RNA 2.5D and 3D structures. Functionality includes automated data loading
> L32: We now provide datasets of RNA 3D structures ready-to-use for machine learning model benchmarking in seven

## 星数曲线

```mermaid
xychart-beta
    title "cgoliver/rnaglib 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-25", "2026-12-26"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-27 46 → 2026-12-26 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `f6f9840ac1c4` · [字段定义](../../DATASET.md)*
