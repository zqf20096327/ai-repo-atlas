# featrs/featrs

⭐ 77 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/featrs/featrs) · [官网](https://crates.io/crates/featrs) · 个人维护

**Rust/Python 的 Polars 原生特征工程库**

受 scikit-learn 启发的特征工程库，同时提供 Rust crate 与 Python 包：所有变换基于 Polars DataFrame 原生执行并保留列名。Python 侧将 50 个 transformer 以 scikit-learn estimator API 暴露，底层为同一套 Rust 代码（PyO3 扩展），Polars 帧经 Arrow C Data Interface 零拷贝跨入 Rust 并释放 GIL。覆盖缩放、编码、插补、分布变换、时间序列/日期特征、文本向量化、特征选择、流式拟合与 Auto* 自动化变换；兼容 Pipeline、ColumnTransformer、cross-validation 与 check_estimator。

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

- 50 个 transformer 经 PyPI 提供，同一 Rust 实现（非 Python 移植）
- 输入输出支持 Polars/pandas/NumPy，set_output 可切换容器
- 支持 scikit-learn Pipeline/clone/check_estimator 与 pickling
- 流式 FitPartial、StreamingPipeline 与 O(1) 内存的 OnlineStatistics

## 适用场景

- 为 Rust 数据流水线做缩放、编码与插补等预处理
- 在 Python 中用 sklearn Pipeline 组合 Rust 实现的 transformer
- 对批量数据流做增量 fit 与懒式 transform
- 生成数据质量报告与推荐预处理方案

## 场景标签

 · 领域:数据科学/机器学习工具

## 证据(README 行号)

> L11: Feature engineering library for Rust and Python, inspired by scikit-learn.
> L13: Built on Polars — all transformations operate natively on `DataFrame` and preserve column names.

## 星数曲线

```mermaid
xychart-beta
    title "featrs/featrs 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 70 --> 78
    line [71, 72, 73, 74, 76, 77, 77]
```

2026-11-18 71 → 2026-12-17 77（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fe49b75c8758` · [字段定义](../../DATASET.md)*
