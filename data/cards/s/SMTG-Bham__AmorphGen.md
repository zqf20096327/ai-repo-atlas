# SMTG-Bham/AmorphGen

⭐ 21 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SMTG-Bham/AmorphGen) · [官网](https://smtg-bham.github.io/AmorphGen/) · 组织维护

**为材料科研人员生成非晶结构的 Python 包：熔淬 MD 与随机放置**

AmorphGen 提供三条工作流：仅凭成分的随机生成、从晶体输入出发的熔淬分子动力学（含 --mq-ensemble 多淬火集合采样）、以及从无序结构目录起跳的混合流程。支持多种计算器后端（MACE、CHGNet、SevenNet、TurboMACE、ACE、LAMMPS 及内置经典势），可经 --model/--accelerator/--engine 三个维度独立组合；MLIP 为可选依赖，基础包不含 torch。MD 与弛豫带 NaN/Inf、近接触等失败检查，支持 YAML 配置与 seed 复现。要求 Python 3.10+，支持 Linux/macOS，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条工作流：随机生成、熔淬 MD（含 ensemble）、混合流程
- 多后端计算器：MACE/CHGNet/SevenNet/ACE/LAMMPS/内置经典势
- 基础包无 torch，MLIP 按需以 extras 安装
- MLIP 失败检查（NaN/Inf、近接触、能量突变）与 seed 复现机制

## 适用场景

- 从化学成分直接生成随机非晶初始结构再批量弛豫
- 对晶体输入做熔淬模拟获得玻璃态构型集合
- 在同一管线中切换机器学习势与经典势做对比计算

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L151: > **MLIPs are optional.** The base package is deliberately torch-free.
> L10:  AmorphGen: Amorphous structure generation via melt-quench MD and random placement.
> L117: AmorphGen requires Python 3.10+ and supports Linux and macOS. Windows is not supported natively; use WSL instead.

## 星数曲线

```mermaid
xychart-beta
    title "SMTG-Bham/AmorphGen 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-13", "2026-12-25"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-26 17 → 2026-12-25 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `582f83a42a34` · [字段定义](../../DATASET.md)*
