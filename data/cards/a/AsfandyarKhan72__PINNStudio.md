# AsfandyarKhan72/PINNStudio

⭐ 52 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/AsfandyarKhan72/PINNStudio) · [官网](https://asfandyarkhan72.github.io/PINNStudio/) · 个人维护

**科研与工程用户的 PINN 图形化求解桌面应用**

开源桌面应用（PySide6），通过图形界面配置、训练与评估物理信息神经网络（PINN），支持 1D-3D 的常微分/偏微分方程正问题与反问题，包括耦合系统。用户无需编写问题专用 Python 脚本即可定义方程、几何、边界条件、网络结构与训练策略；底层基于 DeepXDE 与 PyTorch，可生成可独立运行的训练脚本，并提供实时训练监控、解可视化、误差分析与模型恢复。需 Python 3.11+；GPU 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图形化配置 PINN 正/反问题，覆盖 ODE 与 1D-3D PDE 耦合系统
- 内置 64 个示例（含 DeepXDE 文档示例与论文基准模板）
- 每个问题可导出 DeepXDE/PyTorch 独立脚本，且官方核对了导出脚本与内置求解结果的一致性
- 参数扫描与贝叶斯搜索，多轮结果在同一图上比较

## 适用场景

- 不写 Python 脚本求解 Burgers、Navier-Stokes 等方程的正问题
- 从实验数据反演 Lorenz 系统等模型的未知系数或未知场
- 对网络、采样、训练策略做参数扫描并比较精度
- 导出训练脚本供独立复现与检查

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: PINNStudio is an open-source desktop application for configuring, training, and evaluating physics-informed
> L23: Built on DeepXDE and PyTorch, PINNStudio generates executable training scripts and provides live training
> L110: A GPU is optional. On the test PC (RTX 4090) the GPU trained four of the five timed problems 3 to 19 times faster 

## 星数曲线

```mermaid
xychart-beta
    title "AsfandyarKhan72/PINNStudio 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-05"]
    y-axis "stars" 17 --> 55
    line [20, 31, 35, 37, 40, 48, 51, 52, 52]
```

2026-11-02 20 → 2026-12-05 52（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f9d4c4c761a3` · [字段定义](../../DATASET.md)*
