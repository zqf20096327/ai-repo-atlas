# williambdean/latent-calendar

⭐ 20 · Python · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/williambdean/latent-calendar) · [官网](https://williambdean.github.io/latent-calendar/) · 个人维护

**Python 库：分析与建模周历分布数据（潜在成分混合模型）**

面向数据分析者的 Python 库，用于处理按周历（星期×小时）组织的日历事件分布：提供 DataFrame 无关（基于 narwhals）的转换与聚合，自动集成到 pandas/polars 的 cal 属性，兼容 scikit-learn 管道与转换器；建模方面支持日历混合模型与低维表示。通过 PyPI 安装，或从 GitHub 源码安装最新功能，附带文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DataFrame 无关的周历转换与聚合（基于 narwhals）
- pandas/polars 通过 cal 属性自动集成
- 兼容 scikit-learn 管道与转换器
- 日历混合模型建模与低维表示

## 适用场景

- 分析事件在周历上的分布模式
- 在 pandas/polars 工作流中做周历特征工程
- 用混合模型对周历数据做聚类与降维

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: Analyze and model data on a weekly calendar
> L29: - Model weekly calendar data with a mixture of calendars

## 星数曲线

```mermaid
xychart-beta
    title "williambdean/latent-calendar 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-25 21 → 2026-12-24 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-28 · 置信度 high · 依据 README sha `43bd93416c0c` · [字段定义](../../DATASET.md)*
