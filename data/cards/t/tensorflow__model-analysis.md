# tensorflow/model-analysis

⭐ 1,273 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/tensorflow/model-analysis) · 组织维护

**评估 TensorFlow 模型的分布式指标计算与可视化库**

TFMA 是评估 TensorFlow 模型的 Python 库：以分布式方式在大量数据上计算模型指标，使用与训练时定义一致的指标，并可按数据切片计算、在 Jupyter notebook 中可视化（提供 Slicing Metrics Browser）。依赖 TensorFlow、Apache Beam（本地或 Dataflow 等分布式 runner）与 Apache Arrow。通过 PyPI 安装，源码构建需 protoc；JupyterLab 需额外安装 labextension，1.0 版本前可能存在不向后兼容的变更。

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

- 分布式评估模型，复用训练器中定义的指标
- 指标可按数据切片计算并在 Jupyter notebook 可视化
- 基于 Apache Beam，支持本地与分布式（如 Google Cloud Dataflow）运行
- 可与 Kubeflow Pipelines 集成嵌入 notebook 扩展

## 适用场景

- 在大量数据上分布式评估 TensorFlow 模型指标
- 按用户群体等切片对比模型指标表现
- 在 Jupyter notebook 中可视化模型评估结果
- 在 Kubeflow Pipelines 工作流中嵌入模型评估步骤

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: *TensorFlow Model Analysis* (TFMA) is a library for evaluating TensorFlow
> L193: Apache Beam is required; it's the way that efficient

## 星数曲线

```mermaid
xychart-beta
    title "tensorflow/model-analysis 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-28", "2027-01-02"]
    y-axis "stars" 1270 --> 1274
    line [1271, 1272, 1273, 1273]
```

2026-12-03 1,271 → 2027-01-02 1,273（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `71cda6177aa3` · [字段定义](../../DATASET.md)*
