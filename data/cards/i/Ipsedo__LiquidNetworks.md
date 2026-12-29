# Ipsedo/LiquidNetworks

⭐ 30 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Ipsedo/LiquidNetworks) · 个人维护

**PyTorch 实现的 Liquid Time-Constant 网络训练预测库**

对 Hasani et al.（AAAI 2021）提出的 Liquid Time-Constant 网络的 PyTorch 实现：神经元状态按输入依赖时间常数的 ODE 融合求解器积分，支持不规则采样（逐样本 Δt 来自数据）。提供回归、分类、多标签及 EEG/BFRB 专用任务头，train/predict 命令行接口配合 MLflow 记录损失、指标与检查点。支持 Python ≥ 3.14，可从 PyPI、uv 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 融合求解器 LTC 单元，支持不规则采样（逐步 Δt 来自数据）
- 任务头覆盖回归、分类、多标签及 EEG/BFRB 传感器数据
- MLflow 实验跟踪与周期性检查点
- train/predict 命令行接口与 Python API 双入口

## 适用场景

- 对时间序列做回归或分类建模训练 LTC 网络
- 在 MotionSense 等数据集上训练并评估模型
- 利用 MLflow 跟踪训练指标与检查点

## 场景标签

`模型训练` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L9: PyTorch implementation of **Liquid Time-Constant networks** (Hasani et al., AAAI 2021), with
> L10: task-specific heads, a `train` / `predict` command-line interface and MLflow experiment tracking.
> L31: - Task heads: regression, positive regression, classification (per step or last step),

## 星数曲线

```mermaid
xychart-beta
    title "Ipsedo/LiquidNetworks 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-29"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-18 30 → 2026-12-29 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `507da81aa91c` · [字段定义](../../DATASET.md)*
