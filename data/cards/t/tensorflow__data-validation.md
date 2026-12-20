# tensorflow/data-validation

⭐ 788 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/tensorflow/data-validation) · 组织维护

**面向 ML 工程的数据探索与校验库**

TFDV 是用于探索与验证机器学习数据的 Python 库，提供训练/测试数据的可扩展统计摘要计算、自动生成数据 schema（必填值/取值范围/词表）、异常检测（缺失特征、越界值、类型错误）以及配套的 schema 与异常查看器，并与 Facets 集成做特征分布可视化。设计上与 TensorFlow 和 TFX 配合，借助 Apache Beam 支持本地及分布式计算。通过 PyPI 安装，也可用 Docker 或源码构建，仅支持 macOS 与 Ubuntu 的 64 位系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练/测试数据统计摘要的可扩展计算
- 自动生成数据 schema 与异常检测
- 与 Facets 集成的分布可视化与特征对比
- 基于 Apache Beam 支持本地与分布式运行

## 适用场景

- 训练前探索数据分布并生成 schema
- 检测线上/新批次数据中的异常值
- 在 TFX 流水线中做数据校验环节

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: *TensorFlow Data Validation* (TFDV) is a library for exploring and validating
> L9: and to work well with TensorFlow and TensorFlow Extended (TFX).
> L16: * Automated data-schema

## 星数曲线

```mermaid
xychart-beta
    title "tensorflow/data-validation 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-03", "2026-12-20"]
    y-axis "stars" 785 --> 789
    line [786, 787, 788, 788]
```

2026-11-21 786 → 2026-12-20 788（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `59487ccadcf6` · [字段定义](../../DATASET.md)*
