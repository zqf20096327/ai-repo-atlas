# DI-PASSIONATE/ORCA

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/DI-PASSIONATE/ORCA) · [官网](https://di-passionate.github.io/ORCA/) · 组织维护

**为 RFIC 设计者生成参数化版图并用 AI 模型预测 S-参数**

ORCA 是面向射频集成电路（RFIC）元件的开源 EDA 工具链：从参数化几何类批量生成 GDS 版图（gdsfactory），经设计规则检查（KLayout）、网格划分（gds2palace/gmsh）与 Palace 全波电磁仿真，再训练 PyTorch 神经网络代理模型（Optuna 调参），导出 ONNX 供 COBRA 等电路优化器加载。用户可通过 GUI 或 Python 脚本驱动各阶段，阶段可跳过、支持断点续跑，并可发布模型到 Hugging Face Hub。需要 Python 3.11–3.13，EM 仿真需安装 Palace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 从参数化几何类批量生成数千个可制造的 GDS 版图变体
- 基于 Palace 的全波 EM 仿真，可在笔记本、工作站或 Slurm HPC 集群运行
- PyTorch 代理模型 + Optuna 自动调参，导出仅需 onnxruntime 的便携 ONNX 模型
- 支持将训练好的模型发布到 Hugging Face Hub 共享

## 适用场景

- 为片上电感/变压器等 RFIC 元件构建代理模型，替代逐次电磁仿真
- 给电路优化器 COBRA 提供可复用的 S-参数预测模型
- 自定义几何类与层叠 XML，为自有工艺元件建立代理模型
- 在 Slurm 集群上批量运行 EM 仿真数据生产

## 场景标签

 · 领域:EDA/集成电路设计自动化

## 证据(README 行号)

> L25: **ORCA** builds neural-network surrogate models of RF integrated circuit components, such as on-chip inductors and 
> L31: 3. trains a PyTorch model to predict S-parameters from the geometry and frequency, with hyperparameters tuned by Op
> L34: The whole flow is built on open-source tools, from layout to trained model.

## 星数曲线

```mermaid
xychart-beta
    title "DI-PASSIONATE/ORCA 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-21"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-10 11 → 2026-12-21 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `05abccaec65f` · [字段定义](../../DATASET.md)*
