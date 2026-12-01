# mlr-org/mlr3torch

⭐ 57 · R · NOASSERTION · 推送 2026-11-13 · [GitHub](https://github.com/mlr-org/mlr3torch) · [官网](https://mlr3torch.mlr-org.com) · 组织维护

**R 用户在 mlr3 生态中构建训练深度学习模型的框架**

基于 torch 的 mlr3 生态深度学习框架，提供开箱即用的 Learner（MLP 等）用于表格分类/回归与图像分类，也可通过 mlr3pipelines 的 PipeOpTorch 算子在 Graph 中连接层来自定义网络结构。支持 lazy_tensor 类型实现延迟张量预处理、回调定制训练循环、训练检查点与恢复，并与 mlr3 的重采样、基准测试、并行化及 mlr3tuning 调参集成。通过 CRAN 安装，实验期（experimental）生命周期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 开箱即用的 mlr3 Learner（表格分类/回归、图像分类）
- 用 PipeOpTorch 算子以 Graph 语言定义自定义网络架构
- lazy_tensor 类型支持延迟预处理与多模态数据
- 训练检查点与恢复，含回调状态

## 适用场景

- 在 mlr3 工作流中用几行代码训练 MLP 等深度学习模型
- 通过管道 Graph 搭建自定义神经网络架构
- 对含张量列的多模态数据做分类/回归
- 结合 mlr3tuning 对网络超参数进行调优

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L35: `mlr3torch` is a deep learning framework for the
> L38: and evaluate deep learning models in a few lines of code, without
> L158: - **Off-the-shelf learners** are readily available as `mlr3::Learner`s,

## 星数曲线

```mermaid
xychart-beta
    title "mlr-org/mlr3torch 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-12-01"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-10-29 56 → 2026-12-01 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ce039425d696` · [字段定义](../../DATASET.md)*
