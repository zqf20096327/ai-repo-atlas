# azukds/tubular

⭐ 109 · Python · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/azukds/tubular) · [官网](https://tubular.readthedocs.io/en/latest/index.html) · 组织维护

**面向 ML 管线的表格数据特征工程与预处理库**

tubular 为表格数据实现机器学习管线常用的预处理步骤， transformers 兼容 scikit-learn Pipelines，每个变换器提供 fit 与 transform 方法。基于 narwhals 编写，可同时用于 pandas 与 polars 数据框。覆盖 capping、日期处理、缺失值填补、映射、类别编码、数值运算等变换类型，支持将变换器与管线序列化为 JSON 保存和读取。经 PyPI 安装，使用文档托管在 readthedocs，示例以 doctest 形式维护在 docstring 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 变换器兼容 scikit-learn Pipelines，含 fit/transform 方法
- 基于 narwhals，pandas 与 polars 数据框均可使用
- 支持将变换器和管线以 JSON 格式保存与读取
- 覆盖填补、capping、类别编码、日期、数值运算等变换

## 适用场景

- 为机器学习建模前的表格数据做预处理与特征工程
- 在 pandas 与 polars 间保持同一套预处理代码
- 以 JSON 形式持久化并复用预处理管线

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L11: `tubular` implements pre-processing steps for tabular data commonly used in machine learning pipelines.
> L13: The transformers are compatible with scikit-learn Pipelines. Each has a `transform` method to apply the pre-process
> L15: The transformers in `tubular` are written in narwhals narwhals, so are agnostic between pandas and polars dataframe

## 星数曲线

```mermaid
xychart-beta
    title "azukds/tubular 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-13", "2026-12-23"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-24 109 → 2026-12-23 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f5afcb2953fa` · [字段定义](../../DATASET.md)*
