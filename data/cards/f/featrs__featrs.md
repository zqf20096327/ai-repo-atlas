# featrs/featrs

⭐ 77 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/featrs/featrs) · [官网](https://crates.io/crates/featrs) · 个人维护

**Rust/Python 特征工程库，兼容 scikit-learn API 并基于 Polars**

为 Rust 和 Python 提供特征工程转换器，构建在 Polars 之上，所有转换原生操作 DataFrame 并保留列名。Python 包通过 PyO3 暴露 50 个转换器，遵循 scikit-learn estimator API（get_params/clone/Pipeline/ColumnTransformer/check_estimator），支持 Polars、pandas、NumPy 输入输出。覆盖缩放、编码、插补、时间序列特征、文本向量化、特征选择、流式 fit_partial 与数据诊断等类别。Python 需 3.11+；非预编译平台从源码构建需 Rust 1.91+。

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

- 基于 Polars 的零拷贝转换，Rust 计算期间释放 GIL
- 50 个 Python 转换器遵循 scikit-learn estimator API，同一 Rust 实现
- 支持流式批量拟合（FitPartial/StreamingPipeline）与漂移检测诊断
- Auto* 转换器按列统计自动选择缩放/插补策略与预处理计划

## 适用场景

- 在 Rust 或 Python 数据管道中对表格数据做缩放、编码、插补
- 用 scikit-learn Pipeline 组合特征工程步骤并保留列名
- 对批量数据流做增量拟合统计与特征变换
- 生成数据质量报告与分布漂移检测

## 场景标签

 · 领域:数据科学/机器学习工具

## 证据(README 行号)

> L11: Feature engineering library for Rust and Python, inspired by scikit-learn.
> L13: Built on Polars — all transformations operate natively on `DataFrame` and preserve column names.
> L40: of the crate's transformers behind scikit-learn's estimator API: scalers,

## 星数曲线

```mermaid
xychart-beta
    title "featrs/featrs 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-14", "2027-01-01"]
    y-axis "stars" 72 --> 78
    line [73, 74, 76, 77, 77]
```

2026-12-02 73 → 2027-01-01 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d0ebd4818f3b` · [字段定义](../../DATASET.md)*
