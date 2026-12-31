# REIL-UConn/modular-ml

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/REIL-UConn/modular-ml) · [官网](https://modular-ml.readthedocs.io) · 组织维护

**面向科研 R&D 的模块化可复现 ML 实验框架**

ModularML 是一个后端无关的 Python 机器学习框架，用于设计、训练和评估 ML pipeline，面向科研与科学工作流。核心机制包括：FeatureSet 数据容器与视图、可分层/分组/三元组采样的 sampler、统一封装 PyTorch/TensorFlow/scikit-learn 模型的后端包装器、DAG 形式的 ModelGraph 多分支模型图、多目标 AppliedLoss、Train/Fit/Eval 分阶段训练编排，以及基于配置序列化的可复现性——所有实验可导出为单个 .mml 文件共享。要求 Python >= 3.10，Apache 2.0 许可。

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

- FeatureSet/FeatureSetView 结构化数据容器与命名数据划分
- Torch/TensorFlow/scikit-learn 统一后端包装器与 DAG ModelGraph
- TrainPhase/FitPhase/EvalPhase 分阶段训练编排与 Experiment 容器
- 配置/状态序列化，实验可导出为单一 .mml 文件

## 适用场景

- 搭建多分支、多后端模型的科学机器学习实验
- 通过配置驱动的实验定义保证结果可复现并分享 .mml 文件
- 对同一实验计划做交叉验证等跨折回放
- 电池建模等科研领域的特征工程与训练流程管理

## 场景标签

`科研工具` `MLOps` · 领域:学习与行业

## 证据(README 行号)

> L11: ModularML is a flexible, backend-agnostic machine learning framework for designing, training, and evaluating machin
> L31: - Use your own **PyTorch or TensorFlow models**, select from pre-existing templates, or wrap third-party estimators

## 星数曲线

```mermaid
xychart-beta
    title "REIL-UConn/modular-ml 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d5e2c22f94c8` · [字段定义](../../DATASET.md)*
