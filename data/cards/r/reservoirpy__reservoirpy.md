# reservoirpy/reservoirpy

⭐ 667 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/reservoirpy/reservoirpy) · [官网](https://reservoirpy.readthedocs.io/) · 组织维护

**面向研究者的储层计算库：构建回声状态网络并做时序预测**

基于 Python 的储层计算库，用于创建 Echo State Networks 等架构。支持多储层与深储层的复杂结构、反馈回路、离线与在线训练、序列级并行化、稀疏矩阵计算，以及 Intrinsic Plasticity、NVAR 等学习规则；可接入 scikit-learn 模型，并通过 hyperopt 库进行超参数探索。提供 Mackey-Glass 混沌时序预测示例、7 个 Colab 教程与论文复现示例，由法国 Inria 波尔多 Mnemosyne 组开发维护。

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

- 支持多储层、深储层、多读出层与反馈回路的复杂架构
- 离线与在线训练、序列并行化、稀疏矩阵计算
- 内置 Intrinsic Plasticity、NVAR 等学习规则
- 基于 hyperopt 的超参数探索图形工具

## 适用场景

- 对混沌时序（如 Mackey-Glass）做预测建模
- 使用回声状态网络做分类任务
- 复现储层计算方向的论文实验
- 通过教程入门储层计算与超参数优化

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: **Simple and flexible library for Reservoir Computing architectures like Echo State Networks (ESN).**
> L22: - advanced learning rules (such as *Intrinsic Plasticity*, *Local Plasticity*, *Homeostatic structural plasticity* 

## 星数曲线

```mermaid
xychart-beta
    title "reservoirpy/reservoirpy 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 662 --> 668
    line [664, 663, 666, 667, 667]
```

2026-11-18 664 → 2026-12-17 667（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0f1cb8e33eb8` · [字段定义](../../DATASET.md)*
