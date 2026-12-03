# stfc/janus-core

⭐ 52 · Python · BSD-3-Clause · 推送 2026-11-30 · [GitHub](https://github.com/stfc/janus-core) · [官网](https://stfc.github.io/janus-core/) · 组织维护

**材料模拟研究者运行/训练机器学习原子间势的工具集**

面向计算材料学场景的 MLIP（机器学习原子间势）工具库，基于 ASE 封装多种 MLIP 架构（MACE、CHGNet、SevenNet、NequIP 等 11 种），提供单点计算、几何优化、分子动力学（NVE/NVT/NPT）、NEB、声子、状态方程、势训练与微调、描述符计算等功能。提供 Python 接口与 janus 命令行工具（支持 YAML 配置文件），默认不安装任何 MLIP，需按 extras 单独安装；另有 Docker/Podman 镜像与 Jupyter Notebook 教程。BSD 3-Clause 许可，由 STFC 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口支持 11 种 MLIP 架构（MACE/CHGNet/SevenNet/NequIP/DPA3/DPA4 等）
- 覆盖单点计算、几何优化、分子动力学、NEB、声子、弹性等计算类型
- 支持 MACE/Nequip/SevenNet 的势训练与微调
- janus CLI + YAML 配置文件，另提供 aiida-mlip 溯源运行

## 适用场景

- 用多种 MLIP 对材料结构做单点能量/力/应力计算
- 跑分子动力学或几何优化等材料模拟任务
- 训练或微调自己的机器学习势
- 通过命令行批量执行并记录模拟配置

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L14: Tools for machine learnt interatomic potentials
> L62: Unless stated otherwise, MLIP calculators and calculations rely heavily on ASE.
> L66: - [x] Support for multiple MLIPs

## 星数曲线

```mermaid
xychart-beta
    title "stfc/janus-core 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-12-03"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-10-31 51 → 2026-12-03 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2d4ba1021ae4` · [字段定义](../../DATASET.md)*
