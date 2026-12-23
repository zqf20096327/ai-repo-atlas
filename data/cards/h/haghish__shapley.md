# haghish/shapley

⭐ 18 · R · NOASSERTION · 推送 2026-11-06 · [GitHub](https://github.com/haghish/shapley) · 个人维护

**R 包：为多模型与集成学习计算加权 SHAP 特征重要性**

shapley 是一个 R 包，计算 WMSHAP（加权平均 SHAP 值）及其 95% 置信区间，用于对多个接近最优的模型、调参网格或 stacked ensemble 进行特征重要性评估与特征选择。以模型性能指标为权重聚合各模型的 SHAP 值，缓解单一“最佳模型”SHAP 值不稳定的问题，尤其在类不平衡场景。支持特征级、域（变量组）级、样本级三种粒度的分析与绘图，并提供基于置换检验的特征间显著性检验与自动化 top 特征筛选方法。面向应用机器学习研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以模型性能为权重计算多模型加权平均 SHAP 值与 95% 置信区间
- 支持特征级、域级、样本级三层 SHAP 分析与绘图
- shapley.test 提供默认 5000 次置换的特征间显著性检验
- 支持 stacked ensemble 与调参网格模型的 SHAP 计算

## 适用场景

- 对 H2O 调参网格中的多个模型综合评估特征重要性
- 类不平衡数据下获得更稳定的 SHAP 特征排序
- 检验两个特征的重要性差异是否统计显著
- 按置信区间下界等标准自动筛选重要特征

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: The `shapley` R package addresses improves accuracy, robustness, and stability of feature importance assessments by
> L26: The `shapley` R package computes the weighted average and confidence intervals of Shapley values from multiple mach

## 星数曲线

```mermaid
xychart-beta
    title "haghish/shapley 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `759cd7785e53` · [字段定义](../../DATASET.md)*
