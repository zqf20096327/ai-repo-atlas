# azukds/tubular

⭐ 109 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/azukds/tubular) · [官网](https://tubular.readthedocs.io/en/latest/index.html) · 组织维护

**为 ML 流水线提供 pandas/polars 通用特征工程变换器**

tubular 是一个 Python 库，为表格数据实现机器学习流水线常用的预处理步骤。变换器以 narwhals 编写，可在 pandas/polars（含 lazyframe）间通用，兼容 scikit-learn Pipeline，每个变换器提供 fit/transform 方法，覆盖封顶、日期、插补、映射、类别编码、数值运算等类别，并支持将变换器与流水线保存/读取为 JSON。通过 PyPI 安装，文档托管于 readthedocs，测试使用 pytest，项目处于活跃开发中并接受贡献。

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

- 基于 narwhals，变换器在 pandas 与 polars（含 lazyframe）间通用
- 兼容 scikit-learn Pipelines，提供 fit/transform 接口
- 支持将变换器与流水线以 JSON 格式保存/读取
- 覆盖封顶、日期、插补、映射、类别编码、数值运算等预处理类别

## 适用场景

- 为机器学习流水线做表格数据的特征工程与预处理
- 在 pandas 与 polars 数据框间复用同一套预处理代码
- 以 JSON 形式持久化与共享预处理流水线

## 场景标签

 · 领域:数据科学/机器学习工具

## 证据(README 行号)

> L11: `tubular` implements pre-processing steps for tabular data commonly used in machine learning pipelines.
> L15: The transformers in `tubular` are written in narwhals narwhals, so are agnostic between pandas and polars dataframe

## 星数曲线

```mermaid
xychart-beta
    title "azukds/tubular 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-13", "2026-12-24"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-25 109 → 2026-12-24 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d17325ce71c2` · [字段定义](../../DATASET.md)*
