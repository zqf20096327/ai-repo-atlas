# AI-SDC/SACRO-ML

⭐ 46 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/AI-SDC/SACRO-ML) · [官网](https://ai-sdc.github.io/SACRO-ML/) · 组织维护

**面向研究者的 ML 模型统计披露控制评估工具包**

sacroml 包用于管理训练后 ML 模型的统计披露控制（SDC），分两条路径：safemodel 在训练前评估训练方案的理论披露风险并支持差分隐私优化器；attacks 在训练后通过模拟攻击评估实证披露风险，集成统一 API 的多种成员推断攻击（LiRA、QMIA）、属性推断、结构指标攻击及元攻击聚合，并生成人类可读报告。支持 scikit-learn 与 PyTorch 模型，ClassifierAttack 可仅凭概率信号运行。由英国 UKRI/DARE UK 等项目资助。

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

- 训练前 ante-hoc 风险评估与训练后 post-hoc 攻击测试两条 SDC 路径
- 统一 API 集成 8 种攻击（LiRA/QMIA/属性推断/结构指标等）
- 输出人类可读的披露风险报告
- 支持 scikit-learn、PyTorch 及 OpenDP/diffprivlib 模型

## 适用场景

- 发布 ML 模型前评估成员推断与属性推断披露风险
- 训练前用 safemodel 筛选低风险的超参数与数据组合
- 在可信研究环境中对研究成果输出做 SDC 检查

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: The `sacroml` package is a collection of tools and resources for managing the statistical disclosure control (SDC) 
> L15: * An **attacks** package that provides *post-hoc* SDC by assessing the empirical disclosure risk of a model through
> L75: This work was supported by UK Research and Innovation as part of the Data and Analytics Research Environments UK (D

## 星数曲线

```mermaid
xychart-beta
    title "AI-SDC/SACRO-ML 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-18", "2026-12-05", "2026-12-06"]
    y-axis "stars" 41 --> 47
    line [42, 44, 45, 46, 46]
```

2026-11-06 42 → 2026-12-06 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9937e16e6722` · [字段定义](../../DATASET.md)*
