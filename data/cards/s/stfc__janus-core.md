# stfc/janus-core

⭐ 55 · Python · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/stfc/janus-core) · [官网](https://stfc.github.io/janus-core/) · 组织维护

**给材料/计算化学研究者：运行机器学习原子间势的计算工具集**

janus-core 提供 Python 接口与 `janus` CLI 两套入口，用于执行基于机器学习原子间势（MLIP）的计算：单点能/力/应力、几何优化、分子动力学（NVE/NVT/NPT）、NEB、声子、状态方程、弹性常数，以及 MACE/Nequip/SevenNet 的势训练与微调。默认不安装任何 MLIP，需通过 extras 单独选择 MACE、CHGNet、GRACE 等 11 种架构。计算依赖 ASE，支持 YAML 配置文件，提供 Jupyter/marimo 的 docker/podman 镜像，BSD-3 许可。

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

- 支持 11 种 MLIP 架构（MACE、CHGNet、SevenNet、NequIP、DPA3/DPA4、UMA 等）
- 覆盖单点计算、几何优化、分子动力学、NEB、声子、状态方程、弹性等计算类型
- 支持 MACE/Nequip/SevenNet 的势训练与微调
- Python API 与 janus CLI 双入口，支持 YAML 配置与 extxyz 输出溯源

## 适用场景

- 用 MLIP 做材料的单点能与几何优化计算
- 跑分子动力学模拟并生成声子/TDEP 输入
- 训练或微调 MACE、Nequip、SevenNet 机器学习势

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L14: Tools for machine learnt interatomic potentials
> L66: - [x] Support for multiple MLIPs
> L116: will read the NaCl structure file and attach the MACE-MP (medium) calculator, before calculating and printing the 

## 星数曲线

```mermaid
xychart-beta
    title "stfc/janus-core 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 51 --> 56
    line [52, 53, 54, 55, 55]
```

2026-11-24 52 → 2026-12-23 55（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fff965448275` · [字段定义](../../DATASET.md)*
