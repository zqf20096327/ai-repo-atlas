# aerdem4/lofo-importance

⭐ 872 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/aerdem4/lofo-importance) · 个人维护

**机器学习特征重要性计算库：逐个移除特征评估影响**

LOFO Importance 通过迭代移除单个特征、重新训练模型并在验证集上评估性能，计算每个特征的重要性均值与标准差。模型无关，未传入模型时默认使用 LightGBM；支持特征分组与高相关特征自动分组，对损害性能的特征给出负重要性。包内另提供 FLOFO（Fast LOFO），基于已训练模型与验证集做组内伪随机置换以加速计算，缓解相关特征高估问题。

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

- 基于所选模型与验证方案迭代移除特征并评估性能
- 支持特征分组及高相关特征自动分组
- 模型无关，未指定模型时默认运行 LightGBM
- 提供 FLOFO 快速版本，基于已训练模型做组内置换

## 适用场景

- 为分类/回归模型筛选对验证集性能有贡献的特征
- 识别在训练集表现好但泛化差的季节性/泄漏特征
- 将 TFIDF 或 OHE 等高维特征分组后统一评估重要性

## 场景标签

 · 领域:机器学习工具/特征工程

## 证据(README 行号)

> L3: LOFO (Leave One Feature Out) Importance calculates the importances of a set of features based on a metric of choice,
> L5: LOFO first evaluates the performance of the model with all the input features included, then iteratively removes one

## 星数曲线

```mermaid
xychart-beta
    title "aerdem4/lofo-importance 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 871 --> 873
    line [872, 872]
```

2026-12-03 872 → 2026-12-04 872（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `61c276a5d1dc` · [字段定义](../../DATASET.md)*
