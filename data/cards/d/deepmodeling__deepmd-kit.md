# deepmodeling/deepmd-kit

⭐ 2,116 · Python · LGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/deepmodeling/deepmd-kit) · [官网](https://docs.deepmodeling.com/projects/deepmd/) · 组织维护 · 中文 README

**面向计算化学研究者：从量子数据训练分子动力学机器学习势**

将量子力学参考数据训练为原子间势的深度学习包，覆盖分子、共价体系、周期固体与金属，支持单机微调到分布式训练与 MPI 并行分子动力学。提供 DPA4/DPA4C 预训练模型下载与全模型微调、从零训练工作流，可建模能量、力、维里、偶极、自旋、极化率等性质。支持 TensorFlow/PyTorch/JAX/Paddle 后端，通过 CLI、Python、C/C++、Node.js 接口接入 LAMMPS、i-PI、ASE 等模拟引擎。需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预训练 DPA4 模型下载与全模型微调工作流
- 多后端训练与推理：TensorFlow、PyTorch、JAX、Paddle
- 通过 CLI、Python、C/C++、Node.js 接口部署
- 接入 LAMMPS、i-PI、ASE、GROMACS、OpenMM 等模拟生态

## 适用场景

- 为新材料体系微调预训练的 DPA4 原子间势模型
- 为自定义系统从头训练能量/力预测模型
- 将机器学习势加载进 LAMMPS 跑 MPI 并行分子动力学
- 建模自旋、偶极、态密度等非常规物理性质

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L27: DeePMD-kit turns quantum-mechanical reference data into fast, scalable
> L30: from laptop fine-tuning to distributed training and MPI-parallel molecular
> L45: |🔄|**Backend flexibility**|Train or run supported models with [TensorFlow, PyTorch, JAX, or Paddle][backends], with

## 星数曲线

```mermaid
xychart-beta
    title "deepmodeling/deepmd-kit 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2096 --> 2117
    line [2097, 2099, 2100, 2102, 2104, 2105, 2106, 2108, 2109, 2110, 2111, 2113, 2115, 2116, 2116]
```

2026-12-03 2,097 → 2027-01-02 2,116（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4a4d80fac5a3` · [字段定义](../../DATASET.md)*
