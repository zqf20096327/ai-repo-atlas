# lab-cosmo/upet

⭐ 255 · Python · BSD-3-Clause · 推送 2026-12-16 · [GitHub](https://github.com/lab-cosmo/upet) · [官网](https://lab-cosmo.github.io/upet/latest) · 组织维护

**面向材料模拟研究者的通用机器学习原子间势模型包**

UPET 是基于 Point Edge Transformer 架构、在多种原子级数据集上训练的通用原子间势模型集合，覆盖元素周期表范围的材料建模，可预测复杂原子工作流中的能量与力；另含预测电子态密度、费米能级与带隙的 PET-MAD-DOS 模型。随包附带多组预训练模型（PET-MAD、PET-OAM 等）与多种尺寸，提供 ASE 兼容计算器接口，checkpoint 首次调用时从 HuggingFace 下载并本地缓存，并支持 LAMMPS、i-PI、GROMACS 等模拟软件接口与微调。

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

- 基于 PET 架构的预训练通用原子间势，预测能量与力
- PET-MAD-DOS 模型输出态密度、费米能级与带隙
- ASE 兼容计算器及 LAMMPS/i-PI/GROMACS/TorchSim 接口
- checkpoint 从 HuggingFace 自动下载并缓存

## 适用场景

- 跑分子动力学模拟时用机器学习势计算能量与力
- 做材料筛选与发现时批量评估候选结构
- 预测材料的电子态密度与带隙
- 在预训练势基础上微调出领域专用模型

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L30: **UPET** is a family of universal interatomic potentials for advanced materials
> L33: and they are capable of predicting energies and forces in complex atomistic

## 星数曲线

```mermaid
xychart-beta
    title "lab-cosmo/upet 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-02", "2026-12-19", "2026-12-22"]
    y-axis "stars" 251 --> 256
    line [252, 253, 254, 255, 255]
```

2026-11-23 252 → 2026-12-22 255（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fbd04f68f905` · [字段定义](../../DATASET.md)*
