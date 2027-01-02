# aerdem4/lofo-importance

⭐ 873 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aerdem4/lofo-importance) · 个人维护

**机器学习特征重要性计算库：留一特征法评估各特征贡献**

LOFO Importance 通过逐个移除特征、重训模型并在验证集上评估表现，计算每个特征的重要性均值与跨折标准差，支持自选模型、指标与验证方案；未传入模型时默认使用 LightGBM。支持特征分组（适用于 TFIDF/OHE 等高维特征）与高相关特征自动分组。另提供 FLOFO（Fast LOFO），基于已训练模型对验证集做组内置换，速度更快。以 pip 包形式安装，提供 bar/box/table 三种可视化输出。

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

- 逐特征移除+重训+验证集评估的特征重要性计算
- 默认模型为 LightGBM，且模型无关
- 支持特征分组与高相关特征自动分组
- 提供 FLOFO 快速变体与三种可视化（bar/box/table）

## 适用场景

- 建模前筛选对泛化有贡献的特征
- 识别在训练集过拟合、验证集上无用的季节性特征
- 对 TFIDF/OHE 等高维特征做组级重要性评估

## 场景标签

 · 领域:机器学习/可解释性工具

## 证据(README 行号)

> L3: LOFO (Leave One Feature Out) Importance calculates the importances of a set of features based on a metric of choice,
> L7: If a model is not passed as an argument to LOFO Importance, it will run LightGBM as a default model.

## 星数曲线

```mermaid
xychart-beta
    title "aerdem4/lofo-importance 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 871 --> 874
    line [872, 873, 873]
```

2026-12-03 872 → 2027-01-02 873（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `20d2dd221cd4` · [字段定义](../../DATASET.md)*
