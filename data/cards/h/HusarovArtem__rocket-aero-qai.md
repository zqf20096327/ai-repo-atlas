# HusarovArtem/rocket-aero-qai

⭐ 4 · CMake · MIT · 推送 2026-11-15 · [GitHub](https://github.com/HusarovArtem/rocket-aero-qai) · 个人维护

**火箭气动研究项目：C++ 气动核心、AI 代理模型与量子优化基准**

一个航天工程 R&D 项目：自实现并经核验的 Barrowman 法火箭气动模型与质点飞行模拟器（C++，经 pybind11 绑定到 Python），扩展 PyTorch 代理模型，并在同一目标函数上基准比较三种优化策略——经典数值优化、AI 代理加速的贝叶斯搜索、QUBO 求解器（模拟退火与 Qiskit 模拟器上的 QAOA）。项目明确声明非 CFD 精度、非飞行认证工具、不主张量子优势，且进度仅完成 2/40 步（Phase A 工具链搭建中），气动核心等阶段尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- C++ Barrowman 气动核心与 3-DOF 质点飞行模拟（含 pybind11 绑定）
- PyTorch/scikit-learn 代理模型与 Optuna 贝叶斯搜索（Phase E 规划）
- Qiskit Aer 上运行 QAOA，与模拟退火、经典优化做同目标基准对比
- 物理核心与 ML/量子层解耦，优化策略可互换

## 适用场景

- 研究 Barrowman 类火箭外形设计问题的优化策略对比
- 学习 C++/pybind11/scikit-build 的科研工程项目结构
- 在模拟器上比较 QAOA 与经典/量子启发优化器的解质量与耗时

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: (not a validated flight-certification tool), extended with machine
> L22: The project benchmarks three competing optimization strategies against
> L81: |**PyTorch / scikit-learn**|AI surrogate model (Phase E)|

## 星数曲线

```mermaid
xychart-beta
    title "HusarovArtem/rocket-aero-qai 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ac594356c4e3` · [字段定义](../../DATASET.md)*
