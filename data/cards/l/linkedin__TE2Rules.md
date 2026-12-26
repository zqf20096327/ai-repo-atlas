# linkedin/TE2Rules

⭐ 65 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/linkedin/TE2Rules) · 组织维护

**用规则列表解释树集成模型（如 XGBoost）的 Python 库**

面向二分类任务的树集成模型（XGBoost、Random Forest）提供基于 Apriori 规则挖掘的规则提取：ModelExplainer 接收已训练模型与训练数据，输出解释正类预测的必要且充分条件的规则列表。提供 min_precision、num_stages、jaccard_threshold 等可调参数控制可解释性、忠实度、运行时间与覆盖范围，并通过 get_fidelity() 评估规则列表与原模型的一致性。以 PyPI 包发布，附文档站与论文复现脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Apriori 规则挖掘从树集成提取规则列表
- min_precision/num_stages/jaccard_threshold 可调参数控制规则质量与运行时间
- get_fidelity() 输出整体/正类/负类保真度
- 支持生成全部可能解释并按领域筛选（longer_rules）

## 适用场景

- 解释医疗等高风险领域 ML 模型的具体决策依据
- 为已训练的 XGBoost/随机森林模型提取可读规则
- 对单个样本查找所有能解释其预测的规则组合

## 场景标签

 · 领域:机器学习/可解释性

## 证据(README 行号)

> L8: TE2Rules is a technique to explain Tree Ensemble models (TE) like XGBoost, Random Forest, trained on a binary classi
> L50: TE2Rules contains a ```ModelExplainer``` class with an ```explain()``` method which returns a rule list correspondi

## 星数曲线

```mermaid
xychart-beta
    title "linkedin/TE2Rules 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-26"]
    y-axis "stars" 64 --> 67
    line [66, 65, 65]
```

2026-12-02 66 → 2026-12-26 65（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4f69107264c6` · [字段定义](../../DATASET.md)*
