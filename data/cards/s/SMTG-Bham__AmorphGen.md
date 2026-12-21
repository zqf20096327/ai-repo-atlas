# SMTG-Bham/AmorphGen

⭐ 21 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/SMTG-Bham/AmorphGen) · [官网](https://smtg-bham.github.io/AmorphGen/) · 组织维护

**为材料科研人员生成非晶结构的 Python 包**

AmorphGen 是一个 Python 包，通过熔融-淬火分子动力学（melt-quench MD）与随机放置两种方式生成非晶结构，提供 CLI、Python API 与 YAML 配置三种使用方式，支持随机生成、熔融-淬火、混合三条工作流。计算后端可插拔：MACE、CHGNet、SevenNet、ACE、LAMMPS 等机器学习势通过 pip extras 安装，经典势（Lennard-Jones/Buckingham）内置且不依赖 torch。要求 Python 3.10+，支持 Linux/macOS，Windows 需 WSL；SevenNet 与 MACE 基础模型因 e3nn 版本冲突需分环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条工作流：随机生成（仅组分）、熔融-淬火（晶体输入）、混合路径
- 多计算后端：MACE/CHGNet/SevenNet/ACE/LAMMPS/经典势，按 extras 安装
- MLIP 失败检查：NaN/Inf、近距离接触、能量突变时中止
- seed 机制使随机放置与 MD 初始化可复现

## 适用场景

- 从组分出发批量生成非晶初始结构并做 MLIP 弛豫
- 从晶体输入运行熔融-淬火模拟获得玻璃态结构
- 对已有无序结构目录跳过升温阶段做批量弛豫

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10:  AmorphGen: Amorphous structure generation via melt-quench MD and random placement.
> L71:  Supported backends
> L117: AmorphGen requires Python 3.10+ and supports Linux and macOS. Windows is not supported natively; use WSL instead.

## 星数曲线

```mermaid
xychart-beta
    title "SMTG-Bham/AmorphGen 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-13", "2026-12-21"]
    y-axis "stars" 14 --> 22
    line [15, 17, 18, 19, 20, 21, 21]
```

2026-11-22 15 → 2026-12-21 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `62e414b59618` · [字段定义](../../DATASET.md)*
