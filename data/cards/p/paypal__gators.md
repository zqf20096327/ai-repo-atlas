# paypal/gators

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/paypal/gators) · [官网](https://paypal.github.io/gators/) · 组织维护

**基于 Polars 的 Python 数据预处理与特征工程库（131 个 sklearn 风格转换器）**

PayPal PSP 数据团队构建在 Polars 之上的预处理与特征工程库，提供 131 个跨 12 类别的 sklearn 风格转换器，覆盖清洗、离群值裁剪、类别编码、数值/字符串/日期特征生成、缺失值插补、离散化、缩放、降维与特征选择。采用 .fit()/.transform() 统一接口，Pipeline 可链式组合；对 LazyFrame 的 transform 返回 LazyFrame，使整条流水线作为单个 Polars 查询执行并支持流式；已拟合流水线可导出 ONNX 用于低延迟推理。通过 PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 131 个转换器跨 12 个类别，sklearn 风格 .fit()/.transform() 接口
- LazyFrame 惰性执行：整条 Pipeline 作为单个 Polars 查询运行，支持流式引擎
- 已拟合 Pipeline 可导出 ONNX 做低延迟推理
- 内置对 scikit-learn 与 feature-engine 的基准测试脚本，一条命令可复现

## 适用场景

- 为机器学习模型准备表格数据的清洗、编码与插补流程
- 在 notebook 与生产环境间使用同一份预处理代码
- 对大规模数据用惰性/流式执行预处理流水线
- 将预处理流水线导出为 ONNX 部署低延迟推理

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L18: Gators is a library built on top of Polars, designed to streamline your entire ML workflow from raw data to product
> L25: - **🔄 Unified API**: Consistent sklearn-style `.fit()` and `.transform()` interface
> L30: - **📤 ONNX Export**: Export fitted pipelines to ONNX for low-latency inference (most transformers supported; see ON

## 星数曲线

```mermaid
xychart-beta
    title "paypal/gators 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-23", "2026-12-09"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-10 30 → 2026-12-09 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b8daa92ac4de` · [字段定义](../../DATASET.md)*
