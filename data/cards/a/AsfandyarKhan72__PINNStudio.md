# AsfandyarKhan72/PINNStudio

⭐ 54 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/AsfandyarKhan72/PINNStudio) · [官网](https://asfandyarkhan72.github.io/PINNStudio/) · 个人维护

**PINN 图形化桌面平台：无需写脚本配置训练物理信息神经网络**

开源桌面应用，通过图形界面配置、训练和评估物理信息神经网络（PINN），支持常微分与偏微分方程的正向和逆向问题，覆盖 1D 到 3D 耦合系统。用户可在界面中定义控制方程、几何域、初始/边界条件、网络结构与训练策略而无需编写 Python 脚本。基于 DeepXDE 和 PyTorch 构建，生成可独立运行的训练脚本，提供实时训练监控、解可视化、参考误差分析与模型恢复，并内置 64 个示例与参数扫描、贝叶斯搜索功能。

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

- 正向/逆向问题：可从测量数据学习未知系数或未知场
- 内置 64 个示例（49 个 DeepXDE 示例 + 15 个自带模板）
- 导出 DeepXDE/PyTorch 独立脚本，89/93 配置与界面训练 bitwise 一致
- 参数扫描支持逐一变量、全组合与贝叶斯搜索

## 适用场景

- 不解偏微分方程编程也能求解 ODE/PDE 正问题
- 从实验数据反演 Lorenz 系数等未知参数
- 教学场景中演示 PINN 训练过程与误差分析
- 批量扫描网络与训练超参并对比结果曲线

## 场景标签

 · 领域:科学计算/机器学习

## 证据(README 行号)

> L17: PINNStudio is an open-source desktop application for configuring, training, and evaluating physics-informed
> L23: Built on DeepXDE and PyTorch, PINNStudio generates executable training scripts and provides live training

## 星数曲线

```mermaid
xychart-beta
    title "AsfandyarKhan72/PINNStudio 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 17 --> 57
    line [20, 31, 35, 37, 40, 48, 51, 52, 53, 54, 54]
```

2026-11-19 20 → 2026-12-18 54（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b5a3ffc0ecfc` · [字段定义](../../DATASET.md)*
