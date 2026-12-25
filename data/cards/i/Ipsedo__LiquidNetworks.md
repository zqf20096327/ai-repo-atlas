# Ipsedo/LiquidNetworks

⭐ 30 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Ipsedo/LiquidNetworks) · 个人维护

**Liquid Time-Constant 网络的 PyTorch 实现，供时序建模**

基于 PyTorch 实现 Hasani et al.（AAAI 2021）提出的 Liquid Time-Constant 网络：神经元状态按输入相关的 ODE 融合求解器展开积分，支持不规则采样。提供回归、正回归、分类、多标签等任务头及 EEG、BFRB 专用头，损失与指标随任务类型记录；train/predict 命令行接口配合 MLflow 做实验跟踪与周期检查点。要求 Python ≥ 3.14，支持 pip/uv 安装或源码运行。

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

- 融合求解器 LTC 单元，可配置状态规模、展开步数与激活函数
- 多种任务头（回归/分类/多标签/EEG/BFRB）与对应损失、指标
- train/predict CLI 与 MLflow 实验跟踪、周期检查点
- 支持数据集给定的逐步 Δt，兼容不规则采样

## 适用场景

- 在不规则采样的传感器时序上训练序列分类模型
- 复现 Liquid Time-Constant 网络论文的实验
- 用 MLflow 跟踪时序模型训练过程与指标

## 场景标签

 · 领域:深度学习/时序建模

## 证据(README 行号)

> L9: PyTorch implementation of **Liquid Time-Constant networks** (Hasani et al., AAAI 2021), with
> L10: task-specific heads, a `train` / `predict` command-line interface and MLflow experiment tracking.

## 星数曲线

```mermaid
xychart-beta
    title "Ipsedo/LiquidNetworks 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-18 30 → 2026-12-25 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `46bde832c184` · [字段定义](../../DATASET.md)*
