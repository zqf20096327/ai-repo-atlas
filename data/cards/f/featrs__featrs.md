# featrs/featrs

⭐ 76 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/featrs/featrs) · [官网](https://crates.io/crates/featrs) · 个人维护

**Rust 特征工程库：基于 Polars 提供预处理转换器**

受 scikit-learn 启发、构建在 Polars 之上的 Rust 特征工程库，所有转换作用于 DataFrame 并保留列名。提供缩放、归一化、类别编码、缺失值填补、多项式/时序特征生成、文本向量化、特征选择与 Pipeline 组合等约 50 个转换器，含按列统计自动选择策略的 AutoScaler/AutoImputer/AutoPipeline，以及输出 schema 报告与数据质量报告。通过 Cargo 依赖引入，MIT 许可。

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

- 约 50 个转换器覆盖缩放、编码、填补、生成、选择、Pipeline
- AutoScaler/AutoImputer/AutoPipeline 按列统计自动选择策略
- Pipeline/ColumnTransformer/FeatureUnion/CachedPipeline 组合机制
- FeatureNamesOut 与 validate_schema 提供输出列与输入校验

## 适用场景

- 为 Rust 数据科学流水线做表格特征预处理
- 对时间序列生成滞后、滚动窗口与差分特征
- 文本列的词袋/TF-IDF/n-gram 特征提取
- 自动推断并组装整表预处理 Pipeline

## 场景标签

 · 领域:数据科学/机器学习工具

## 证据(README 行号)

> L9: Feature engineering library for Rust, inspired by scikit-learn.
> L11: Built on Polars — all transformations operate natively on `DataFrame` and preserve column names.
> L37: |Category|Component|Description|

## 星数曲线

```mermaid
xychart-beta
    title "featrs/featrs 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 68 --> 77
    line [69, 70, 71, 72, 73, 74, 76, 76]
```

2026-11-13 69 → 2026-12-12 76（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8bc812ed8e48` · [字段定义](../../DATASET.md)*
