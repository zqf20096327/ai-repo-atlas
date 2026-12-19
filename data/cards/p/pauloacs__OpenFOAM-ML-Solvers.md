# pauloacs/OpenFOAM-ML-Solvers

⭐ 28 · C++ · MIT · 推送 2026-12-12 · [GitHub](https://github.com/pauloacs/OpenFOAM-ML-Solvers) · 个人维护

**给 CFD 研究者提供 ML 代理模型加速的 OpenFOAM 求解器**

在 OpenFOAM v2512 基础上构建的一组机器学习增强求解器（DLpisoFoam、DLbuoyantPimpleFoam 等），用深度学习代理模型预测压力与压力-速度修正，以加速等温与热 CFD 仿真。提供两种工作流：Classic 离线生成数据、训练代理模型后运行求解器；AUTO 在同一仿真运行中采样并自训练代理模型，另有 oracle 求解器用于参考场回放的集成收益诊断。需 OpenFOAM v2512、Conda/Python 3.11 环境并通过 wmake 编译，或使用 Docker 镜像运行。声明称相比标准求解器收敛所需迭代最多减少 40%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 ML 增强的 PISO/PIMPLE 求解器，覆盖 2D/3D 等温与热流
- AUTO 工作流：求解器在 CFD 运行中自动采样并训练代理模型
- 代理后端支持规则网格 CNN 与网格图（mesh-graph）模型，可做压力或压力/速度联合预测
- 提供 Dockerfile（基于 OpenFOAM v2512 官方镜像）与冒烟/集成测试脚本

## 适用场景

- 在电子散热、钝体绕流等场景用代理模型加速 CFD 收敛
- 研究压力泊松方程的机器学习替代与求解器集成方式
- 用 oracle 对照实验评估参考场注入的潜在收益

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: This repository contains **machine learning-enhanced OpenFOAM solvers** that accelerate computational fluid dynamic
> L103: - 🚀 **Accelerated simulations**: Up to 40% less iterations required to convergence when compared to standard OpenF

## 星数曲线

```mermaid
xychart-beta
    title "pauloacs/OpenFOAM-ML-Solvers 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-19"]
    y-axis "stars" 25 --> 29
    line [26, 28, 28]
```

2026-11-20 26 → 2026-12-19 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b50365f5b5f6` · [字段定义](../../DATASET.md)*
