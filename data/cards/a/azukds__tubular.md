# azukds/tubular

⭐ 109 · Python · BSD-3-Clause · 推送 2026-12-11 · [GitHub](https://github.com/azukds/tubular) · [官网](https://tubular.readthedocs.io/en/latest/index.html) · 组织维护

**面向 polars/pandas 数据框的 ML 特征工程与预处理库**

Python 库，为表格数据实现机器学习流程中常用的预处理步骤：封顶、日期处理、缺失值填充、映射、类别编码、数值运算等 36 个 transformer。每个 transformer 提供 fit/transform 方法，可嵌入 scikit-learn Pipeline；实现基于 narwhals，在 pandas 与 polars 数据框间通用，并支持将 transformer 与 pipeline 保存/读取为 json。正在推进 polars lazyframe 支持，README 中附有各 transformer 的兼容性进度表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个预处理 transformer 覆盖封顶/填充/编码/日期/数值运算等
- 基于 narwhals 在 pandas 与 polars 间通用
- transformer 兼容 scikit-learn Pipeline
- 支持 transformer 与 pipeline 的 json 序列化存储

## 适用场景

- 为机器学习建模前的表格数据做特征工程流水线
- 在 pandas 与 polars 之间复用同一套预处理代码
- 把预处理 pipeline 以 json 格式持久化与加载

## 场景标签

 · 领域:数据科学/机器学习工具

## 证据(README 行号)

> L11: `tubular` implements pre-processing steps for tabular data commonly used in machine learning pipelines.
> L13: The transformers are compatible with scikit-learn Pipelines. Each has a `transform` method to apply the pre-process
> L15: The transformers in `tubular` are written in narwhals narwhals, so are agnostic between pandas and polars dataframe

## 星数曲线

```mermaid
xychart-beta
    title "azukds/tubular 星数(近 4 点)"
    x-axis ["2026-11-16", "2026-12-03", "2026-12-13", "2026-12-15"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-16 109 → 2026-12-15 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6f0c6243df6b` · [字段定义](../../DATASET.md)*
