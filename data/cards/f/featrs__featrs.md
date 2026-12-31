# featrs/featrs

⭐ 77 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/featrs/featrs) · [官网](https://crates.io/crates/featrs) · 个人维护

**给 Rust/Python 数据科学家提供基于 Polars 的特征工程转换器**

以 Rust 实现并通过 PyO3 暴露给 Python 的特征工程库，转换器直接作用于 Polars DataFrame 并保留列名。Python 侧提供 50 个遵循 scikit-learn estimator API 的转换器，覆盖缩放、编码、插补、特征选择、文本向量化和时间序列特征，兼容 Pipeline/ColumnTransformer/cross-validation；Rust 侧通过 crates.io 使用。Polars 帧经 Arrow 接口零拷贝进入 Rust，计算期间释放 GIL；提供流式增量 fit 与 LazyFrame 支持。未安装预编译 wheel 的平台需 Rust 1.91+ 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 个 scikit-learn API 兼容转换器，同一份 Rust 实现
- Polars 输入零拷贝跨入 Rust，计算时释放 GIL
- 流式增量拟合（FitPartial/StreamingPipeline）与 LazyFrame 支持
- AutoScaler/AutoImputer/AutoPipeline 按列统计自动选择策略

## 适用场景

- 在 Rust 数据管道里做标准化、编码和插补
- 为 scikit-learn Pipeline 提供基于 Polars 的预处理步骤
- 对分批到达的数据做增量拟合统计量
- 检测数据漂移并生成数据质量报告

## 场景标签

 · 领域:数据科学/机器学习工具

## 证据(README 行号)

> L11: Feature engineering library for Rust and Python, inspired by scikit-learn.
> L39: The `featrs` package on PyPI exposes 50
> L40: of the crate's transformers behind scikit-learn's estimator API: scalers,

## 星数曲线

```mermaid
xychart-beta
    title "featrs/featrs 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-31"]
    y-axis "stars" 72 --> 78
    line [73, 74, 76, 77, 77]
```

2026-12-01 73 → 2026-12-31 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `770782881ac7` · [字段定义](../../DATASET.md)*
