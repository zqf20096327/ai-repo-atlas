# lab-cosmo/flashmd

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/lab-cosmo/flashmd) · [官网](https://papers.nips.cc/paper_files/paper/2025/file/7ffade093764c9a59a777c3cbe346b97-Paper-Conference.pdf) · 组织维护

**长步长分子动力学轨迹预测的通用 ML 模型与集成器**

FlashMD 提供 PyPI 包与预训练模型，用于以比传统 MD 更大的时间步长（如 16-64 fs）预测分子动力学轨迹。模型被训练以复现 r2SCAN 级别的 ab-initio MD。包内含 ASE、LAMMPS、i-PI 三种接口的集成器（VelocityVerlet、Bussi 等），并附配套势能模型。支持通过 metatrain 库从头训练或微调自定义模型；README 提示需配合 Langevin 恒温器并监测能量均分损失，属实验性软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 10-30 倍于常规 MD 的时间步长运行分子动力学
- 提供 ASE/LAMMPS/i-PI 三种接口的集成器
- 预训练模型复现 r2SCAN 级别 ab-initio MD，并附带势能模型
- 支持通过 metatrain 从头训练或微调模型

## 适用场景

- 为材料体系运行大步长加速分子动力学模拟
- 在 LAMMPS 中进行 NPT 系综与 metadynamics 模拟
- 训练或微调针对特定体系的 FlashMD 模型

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: This repository contains custom integrators to run MD trajectories with FlashMD models. These models are
> L4: designed to learn and predict molecular dynamics trajectories using long strides, therefore allowing
> L8: The pre-trained models we make available are trained to reproduce ab-initio MD at the r2SCAN level of theory.

## 星数曲线

```mermaid
xychart-beta
    title "lab-cosmo/flashmd 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-25 61 → 2026-12-24 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6d7093b6974f` · [字段定义](../../DATASET.md)*
