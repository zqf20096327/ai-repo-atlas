# changzhiai/IANN

⭐ 22 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/changzhiai/IANN) · [官网](https://iann.readthedocs.io) · 组织维护

**面向材料科学与计算化学的等变原子间神经网络势框架**

IANN 是一个用于材料科学与计算化学的等变神经网络原子间势框架，实现 PaiNN、NequIP、MACE、EquiformerV2/V3、Allegro、UMA、FastPot 等图神经网络架构，统一通过单一数据对象与单一 Trainer 训练，切换模型仅需修改配置字典中的一个词。支持基于 PyTorch DDP 的多 GPU/多节点分布式训练（SLURM/PBS 脚本）、能量与力预测、不确定性集成计算器，可导出为 torchscript 接入 LAMMPS 分子动力学模拟（含多 GPU 推理），并提供九个预训练基础模型的下载与微调，附带 MCP server 与 Claude Code 技能的 agent 接口。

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

- 统一 Trainer 支持多种等变神经网络势架构，切换模型仅改配置
- 支持 SLURM/PBS 下的多 GPU/多节点分布式训练
- 九个预训练 PaiNN 基础模型可从 HuggingFace Hub 下载并微调
- 导出 torchscript 接入 LAMMPS，支持多 GPU 推理与集成模型

## 适用场景

- 训练自己的原子间势模型来预测材料能量与力
- 用预训练基础模型直接或微调后做分子动力学模拟
- 在集群上做多 GPU/多节点分布式训练
- 把训练好的势模型接入 LAMMPS 做大规模模拟

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L16: IANN (InterAtomic Neural Network) framework is an equivariant interatomic neural network potential framework packag
> L25: - Interface for AI agents
> L168: IANN provides nine pre-trained PaiNN foundation models at three levels of DFT theory (PBE, RPBE and r2SCAN) that y

## 星数曲线

```mermaid
xychart-beta
    title "changzhiai/IANN 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-20"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-21 20 → 2026-12-20 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2da5b61052e1` · [字段定义](../../DATASET.md)*
