# featrs/featrs

⭐ 77 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/featrs/featrs) · [官网](https://crates.io/crates/featrs) · 个人维护

**Rust/Python 特征工程库：Polars DataFrame 上的预处理变换器集**

受 scikit-learn 启发的特征工程库，提供 Rust crate 与 Python 双接口；Python 侧通过 PyO3 暴露 50 个变换器，遵循 scikit-learn 的 estimator API（get_params/clone/Pipeline/check_estimator）。全部变换基于 Polars DataFrame 原生执行并保留列名，支持 Polars/pandas/NumPy 输入输出。覆盖缩放、编码、缺失填充、文本向量化、时间序列特征、特征选择、流式增量 fit 与 Auto 自动化管线；另提供数据质量诊断报告与基准测试结果文档。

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

- Polars 帧跨边界零拷贝进入 Rust，计算时释放 GIL
- 50 个变换器兼容 scikit-learn estimator API 与 Pipeline/ColumnTransformer
- 支持流式分批 fit（FitPartial）与 O(1) 内存在线统计
- AutoPipeline/AutoScaler 等按列统计自动选择预处理方案

## 适用场景

- 在 Rust 数据管线中对 Polars DataFrame 做缩放、编码、缺失填充
- 用 sklearn Pipeline 风格组合特征工程步骤并 pickle 已拟合变换器
- 对数据流做增量拟合与流式变换
- 生成数据质量报告并获取推荐的预处理方案

## 场景标签

 · 领域:数据科学/机器学习预处理

## 证据(README 行号)

> L11: Feature engineering library for Rust and Python, inspired by scikit-learn.
> L13: Built on Polars — all transformations operate natively on `DataFrame` and preserve column names.
> L40: of the crate's transformers behind scikit-learn's estimator API: scalers,

## 星数曲线

```mermaid
xychart-beta
    title "featrs/featrs 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-25"]
    y-axis "stars" 71 --> 78
    line [72, 73, 74, 76, 77, 77]
```

2026-11-26 72 → 2026-12-25 77（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `77afd51faeae` · [字段定义](../../DATASET.md)*
