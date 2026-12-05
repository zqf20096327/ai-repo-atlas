# azukds/tubular

⭐ 110 · Python · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/azukds/tubular) · [官网](https://tubular.readthedocs.io/en/latest/index.html) · 个人维护

**给 ML 开发者的表格数据特征工程与预处理库**

实现表格数据机器学习流程中常用预处理步骤的 Python 库，转换器兼容 scikit-learn Pipeline（fit/transform 接口）。基于 narwhals 编写，同一代码可运行于 pandas 或 polars 数据框；提供封顶、日期处理、缺失值填补、映射、类别编码、数值运算等转换器，并支持将转换器与管线以 JSON 格式保存与读取。正逐步支持 polars lazyframe。通过 PyPI 安装，文档托管于 readthedocs，示例位于各转换器 docstring。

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

- 基于 narwhals，同一转换器在 pandas 与 polars 间通用
- 兼容 scikit-learn Pipelines 的 fit/transform 接口
- 支持将转换器与管线保存/读取为 JSON 格式
- 提供封顶、填补、日期提取、编码等约 30 种转换器

## 适用场景

- 在机器学习流程中做表格数据的预处理与特征工程
- 在 pandas 与 polars 之间保持同一套预处理代码
- 以 JSON 格式保存和复用预处理管线

## 场景标签

 · 领域:数据科学/机器学习工具

## 证据(README 行号)

> L11: `tubular` implements pre-processing steps for tabular data commonly used in machine learning pipelines.
> L13: The transformers are compatible with scikit-learn Pipelines. Each has a `transform` method to apply the pre-process
> L15: The transformers in `tubular` are written in narwhals narwhals, so are agnostic between pandas and polars dataframe

## 星数曲线

```mermaid
xychart-beta
    title "azukds/tubular 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 108 --> 111
    line [109, 110, 110]
```

2026-11-02 109 → 2026-12-05 110（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2e4e75315889` · [字段定义](../../DATASET.md)*
