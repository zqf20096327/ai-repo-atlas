# general-molecular-simulations/so3lr

⭐ 308 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/general-molecular-simulations/so3lr) · [官网](https://arxiv.org/abs/2611.06237) · 组织维护

**覆盖全元素的预训练机器学习力场，用于分子动力学模拟**

SO3LR 是预训练的机器学习力场，将 SO3krates 神经网络与通用成对力场（短程排斥、长程静电与色散）结合，用于反应性（生物）分子模拟，元素覆盖 H 到 At（Z=1–85）。提供命令行接口做几何优化、分子动力学与评估，也可作为 ASE calculator 在 Python 中调用；模型随包内置、按名称选择，另有 Colab notebook 与网页版可免本地安装；训练与测试数据集发布于 Zenodo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预训练模型随包内置，按名称选择（-s/-m/-l 三档及原版 so3lr）
- CLI 支持几何优化、分子动力学与评估，支持 YAML 设置文件
- CPU-only 机器可用 C++/OpenMP 引擎运行 MD 与几何优化
- 可作为 ASE calculator（So3lrCalculator）在 Python 中使用

## 适用场景

- 对生物分子体系运行机器学习力场驱动的分子动力学
- 对包含周期表 1–85 号元素的体系做几何优化与能量评估
- 在 Colab 或网页版中免安装试用力场模拟
- 基于发布的数据集进行微调或从头训练

## 场景标签

 · 领域:计算化学/分子模拟

## 证据(README 行号)

> L13: SO3LR - pronounced *Solar* - is a pretrained machine-learned force field for
> L49: SO3LR provides a command-line interface for geometry optimization, molecular
> L63: To use SO3LR as an ASE calculator:

## 星数曲线

```mermaid
xychart-beta
    title "general-molecular-simulations/so3lr 星数(近 11 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-15"]
    y-axis "stars" 296 --> 309
    line [297, 298, 299, 300, 301, 302, 303, 304, 307, 308, 308]
```

2026-11-16 297 → 2026-12-15 308（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `01fa9ad3c1e5` · [字段定义](../../DATASET.md)*
