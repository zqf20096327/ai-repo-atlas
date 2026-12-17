# azukds/tubular

⭐ 109 · Python · BSD-3-Clause · 推送 2026-12-15 · [GitHub](https://github.com/azukds/tubular) · [官网](https://tubular.readthedocs.io/en/latest/index.html) · 组织维护

**面向 polars/pandas 数据框的 ML 特征工程预处理库**

实现表格数据机器学习流程中常用的预处理步骤，提供约 30 余个 transformer（截断、缺失值填充、日期处理、类别编码、数值运算、映射等），每个均含 fit/transform 方法，可直接嵌入 scikit-learn Pipeline。transformer 基于 narwhals 编写，同一代码在 pandas 与 polars 后端下运行，并以表格跟踪各 transformer 的 polars/lazyframe/json 兼容状态，polars lazyframe 支持正在推进中。支持将 transformer 与 pipeline 序列化为 json 保存与读取。安装走 PyPI，本地开发测试用 git clone 加 uv 与 pytest。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 scikit-learn Pipeline 的 fit/transform 接口
- 基于 narwhals，pandas 与 polars 双后端可用
- 支持 transformer/pipeline 的 json 序列化保存与读取
- 以兼容性表格公开各 transformer 的 polars/lazyframe/json 支持状态

## 适用场景

- 在 ML 建模前对表格数据做填充、编码、截断等预处理
- 同一套预处理代码在 pandas 与 polars 数据框间切换
- 以 json 格式持久化预处理 pipeline 供部署复用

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
    x-axis ["2026-11-18", "2026-12-03", "2026-12-13", "2026-12-17"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-18 109 → 2026-12-17 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `edb31fbc2b68` · [字段定义](../../DATASET.md)*
