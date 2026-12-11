# himelmallick/IntegratedLearner

⭐ 35 · R · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/himelmallick/IntegratedLearner) · 个人维护

**多组学分类与预测的 R 机器学习包**

提供 IntegratedLearner R 包，以 MultiAssayExperiment 为主要输入，在统一接口下支持二分类、多分类、连续与生存结局的多组学预测。机制上支持早期与晚期融合、可配置的层权重与特征筛选（CV 折内拟合以防泄漏）、嵌套交叉验证评估与特征重要性输出。已进入 Bioconductor devel；BART 相关工作流需要 bartMachine 与 Java 环境，不可用时可用其他学习器替代；多核/多节点并行标注为尚未提供。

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

- 统一接口支持 binary、multiclass、continuous、survival 四类结局
- 早期与晚期融合同接口，含层权重与特征重要性可解释性输出
- 折内筛选防泄漏与嵌套交叉验证性能评估
- 生存结局走原生 ILsurv 后端，支持 13 种 surv.* 学习器

## 适用场景

- 对多个纵向与横断面组学层做整合预测建模
- 构建多组学分类模型并评估预测性能
- 识别有机制意义的组学特征以形成可检验假设
- 做生存结局的多组学加权融合分析

## 场景标签

 · 领域:生物信息学/多组学建模

## 证据(README 行号)

> L5: The repository houses the **`IntegratedLearner`** R package for multi-omics prediction and classification. Binary, m
> L49: * Supports binary, multiclass, continuous, and survival outcomes
> L68: **`IntegratedLearner`** provides an integrated machine learning framework to 1) consolidate predictions by borrowin

## 星数曲线

```mermaid
xychart-beta
    title "himelmallick/IntegratedLearner 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-03", "2026-12-11"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-12 34 → 2026-12-11 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `38c0a07bd3c7` · [字段定义](../../DATASET.md)*
