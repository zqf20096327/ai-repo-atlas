# Evovest/EvoTrees.jl

⭐ 202 · Julia · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Evovest/EvoTrees.jl) · [官网](https://evovest.github.io/EvoTrees.jl/dev/) · 组织维护

**Julia 语言的支持 CPU/GPU 的梯度提升树库**

Julia 实现的提升树（boosted trees）库，基于直方图算法，支持 CPU 与 GPU 训练，提供多种损失函数包括多目标的最大似然方法。提供 EvoTreeRegressor/EvoTreeClassifier/EvoTreeCount/EvoTreeMLE 四类模型构造器，通过 fit 训练并支持早停与评估指标；输入支持 Matrix 与 DataFrames（自动识别数值与类别特征，类别特征最多 255 层级）；内置 Linear TreeShap 精确 Shapley 值计算、特征重要性、树结构可视化（Makie）与 BSON 模型保存/加载；另提供 MLJ 集成与 R 语言绑定。面向使用 Julia 做表格数据回归/分类建模的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU 与 GPU 双后端训练，直方图算法实现
- 四种模型构造器覆盖回归、分类、计数与最大似然（含多目标）损失
- 内置 Linear TreeShap，O(LD) 时间内计算精确 Shapley 值
- MLJ 集成接口与 R 语言绑定

## 适用场景

- 对表格数据做回归与分类建模
- 需要 GPU 训练提升树模型
- 解释模型预测（Shapley 值与特征重要性）
- 在 Julia/MLJ 生态中训练树模型

## 场景标签

 · 领域:机器学习/梯度提升树

## 证据(README 行号)

> L7: A Julia implementation of boosted trees with CPU and GPU support.
> L8: Efficient histogram based algorithms with support for multiple loss functions (notably multi-target objectives such 

## 星数曲线

```mermaid
xychart-beta
    title "Evovest/EvoTrees.jl 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-06", "2026-12-21"]
    y-axis "stars" 200 --> 203
    line [201, 202, 202]
```

2026-11-22 201 → 2026-12-21 202（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0daed3c19d60` · [字段定义](../../DATASET.md)*
