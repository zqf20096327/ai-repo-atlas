# lab-cosmo/upet

⭐ 257 · Python · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/lab-cosmo/upet) · [官网](https://lab-cosmo.github.io/upet/latest) · 组织维护

**面向科研的通用机器学习原子间势，预测材料能量与力**

UPET 是一组基于 Point Edge Transformer 架构的通用原子间势模型，跨元素周期表对材料建模，预测复杂原子工作流中的能量与力；另含 PET-MAD-DOS 模型预测态密度、费米能级与带隙。提供多个预训练模型家族（PET-MAD、PET-OAM、PET-OMat 等）多尺寸版本，检查点托管在 HuggingFace 并自动缓存。以 PyPI 包分发，提供 ASE 计算器接口及 LAMMPS、i-PI、GROMACS 等接口，支持微调与不确定性量化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 PET 架构的通用原子间势，预测能量与力
- PET-MAD-DOS 模型预测态密度、费米能级与带隙
- 提供 ASE、LAMMPS（含 KOKKOS GPU）、i-PI、GROMACS 接口
- 支持微调、不确定性量化与批量评估

## 适用场景

- 对跨周期表材料体系跑分子动力学模拟
- 计算材料与分子的电子态密度和带隙
- 在 ASE 工作流中做单点能量与力评估
- 在已有模型基础上微调自己的原子数据集

## 场景标签

`科研工具` `微调` · 领域:学习与行业

## 证据(README 行号)

> L30: **UPET** is a family of universal interatomic potentials for advanced materials
> L33: and they are capable of predicting energies and forces in complex atomistic

## 星数曲线

```mermaid
xychart-beta
    title "lab-cosmo/upet 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-19", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 252 --> 258
    line [253, 254, 255, 256, 257, 257]
```

2026-11-29 253 → 2026-12-28 257（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `073d65b9c39e` · [字段定义](../../DATASET.md)*
