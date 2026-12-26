# azukds/tubular

⭐ 109 · Python · BSD-3-Clause · 推送 2026-12-25 · [GitHub](https://github.com/azukds/tubular) · [官网](https://tubular.readthedocs.io/en/latest/index.html) · 组织维护

**面向 pandas/polars 数据框的表格数据 ML 预处理库**

tubular 是一个 Python 包，为表格数据的机器学习流程提供预处理步骤。各 transformer 提供 fit/transform 方法，兼容 scikit-learn Pipeline；底层基于 narwhals 编写，可同时作用于 pandas、polars 数据框及 polars lazyframe。功能覆盖 capping、日期处理、填补、映射、类别编码与数值运算。支持将 transformer 与 pipeline 保存/读取为 JSON 格式，文档托管于 readthedocs，示例以 doctest 形式保留在 docstring 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 fit/transform 接口并兼容 scikit-learn Pipeline
- 基于 narwhals，支持 pandas/polars 数据框及 polars lazyframe
- 支持将 transformer 与 pipeline 以 JSON 格式保存和读取

## 适用场景

- 在机器学习建模前对表格数据做填补、编码与数值变换
- 构建与 scikit-learn 兼容的预处理 pipeline 并序列化复用
- 同一份预处理代码在 pandas 与 polars 之间切换使用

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
    x-axis ["2026-11-27", "2026-12-03", "2026-12-13", "2026-12-26"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-27 109 → 2026-12-26 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bae073b1e31b` · [字段定义](../../DATASET.md)*
