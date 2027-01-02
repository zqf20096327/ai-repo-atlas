# N-T-Raghava/ml-vern

⭐ 16 · Python · MIT · 推送 2026-07-02 · [GitHub](https://github.com/N-T-Raghava/ml-vern) · [官网](https://ml-vern.readthedocs.io/en/stable/) · 个人维护

**给 ML 开发者的实验跟踪与数据版本管理库**

mlvern 是一个用于组织机器学习工作流的 Python 库，提供数据集指纹注册、数据集与实验的元数据跟踪、结构化实验执行流程、模型工件存取、跨运行的评估对比与预测接口。设计目标围绕可复现性、可追溯性与关注点分离，将数据处理、实验与评估解耦为可复现单元。通过 pip 安装，要求 Python 3.8+、NumPy 和 Pandas，文档托管在 readthedocs。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于指纹的数据集注册与识别
- 数据集、实验与模型的版本化关联追踪
- 跨运行的评估跟踪与比较
- 训练模型的预测接口与数据校验工具

## 适用场景

- 为机器学习项目建立可复现的实验记录
- 跟踪数据集版本并与实验/模型关联
- 对比多次运行的评估结果以选择模型

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L14: mlvern is a Python library for structuring machine learning workflows with consistent dataset handling, experiment 
> L24: - Dataset registration with fingerprint-based identification
> L45: pip install mlvern

## 星数曲线

```mermaid
xychart-beta
    title "N-T-Raghava/ml-vern 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 17, 16, 16]
```

2026-12-28 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0bd10f51b3c7` · [字段定义](../../DATASET.md)*
