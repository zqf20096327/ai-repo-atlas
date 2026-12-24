# tensorflow/transform

⭐ 993 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/tensorflow/transform) · 组织维护

**给 TensorFlow 用户提供全量遍历式的数据预处理库**

tf.Transform 是基于 TensorFlow 的数据预处理库，针对需要对全量数据做完整遍历（full-pass）的变换：如按全量均值/标准差归一化、基于全量数据生成词表将字符串转整数、按观测分布分桶。其输出导出为 TensorFlow 图，供训练与 serving 共用同一图，以避免两阶段变换不一致导致的 skew。基于 Apache Beam 支持本地或分布式计算（含 Google Cloud Dataflow 等 runner），经 PyPI 安装，要求 TensorFlow、Apache Beam、Apache Arrow 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持全量遍历式预处理：均值归一化、全量词表生成、分布分桶
- 输出 TensorFlow 图，训练与 serving 共用同一变换以防止 skew
- 基于 Apache Beam 支持本地与分布式（如 Google Cloud Dataflow）计算
- 提供 PyPI 包、源码构建与 nightly 包三种安装途径

## 适用场景

- 训练前对大规模数据做需要全量统计的预处理
- 保证训练与线上 serving 使用一致的变换逻辑
- 在 Beam runner 上分布式执行预处理流水线

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: *TensorFlow Transform* is a library for preprocessing data with TensorFlow.
> L19: The output of `tf.Transform` is exported as a
> L90: Apache Beam is required; it's the way that efficient

## 星数曲线

```mermaid
xychart-beta
    title "tensorflow/transform 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-24"]
    y-axis "stars" 991 --> 994
    line [992, 993, 993]
```

2026-11-25 992 → 2026-12-24 993（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e1a8f853442b` · [字段定义](../../DATASET.md)*
