# ThomasBury/arfs

⭐ 146 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ThomasBury/arfs) · 个人维护

**给机器学习开发者的全相关特征选择 Python 库**

ARFS 提供 Python 特征选择工具集：包含 Leshy（基于 Boruta/BorutaPy）、BoostAGroota（基于 BoostARoota）、GrootCV（用 LightGBM 在交叉验证折间比较 SHAP 贡献与打乱副本）等方法，另支持 MRMR、Lasso/GLM 选择及树预处理式数值分箱与类别分组。面向做特征工程的机器学习开发者，提供方法选择器、教程与 Web 文档；提示选择结果依赖数据、模型与训练划分，需用保留数据评估下游模型。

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

- GrootCV 通过 LightGBM SHAP 贡献与打乱副本比较做选择
- 提供 Leshy、BoostAGroota、MRMR、Lasso 等多种选择器
- 树预处理学习数值分箱与类别分组
- 提供方法选择器与成套教程文档

## 适用场景

- 为回归或分类任务筛选全相关特征
- 对数值与类别特征做自动分箱离散化
- 按数据与任务挑选合适的特征选择方法

## 场景标签

 · 领域:机器学习/特征工程

## 证据(README 行号)

> L1: # ARFS feature selection
> L43: GrootCV uses LightGBM to compare each predictor's importance with shuffled
> L55: - Apply explicit rules or a quick LightGBM importance screen with basic feature selection. See how the rules measur

## 星数曲线

```mermaid
xychart-beta
    title "ThomasBury/arfs 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-03", "2026-12-08"]
    y-axis "stars" 144 --> 147
    line [145, 146, 146]
```

2026-11-08 145 → 2026-12-08 146（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e8c87e0e3544` · [字段定义](../../DATASET.md)*
