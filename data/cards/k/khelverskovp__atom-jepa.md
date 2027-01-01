# khelverskovp/atom-jepa

⭐ 21 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/khelverskovp/atom-jepa) · [官网](https://arxiv.org/abs/2610.08400) · 个人维护

**3D 原子体系自监督预训练编码器：分子/晶体嵌入与性质预测**

Atom-JEPA 的官方实现，一种针对 3D 原子体系的自监督预训练方法：将结构拆为互补的 context/target 子图，用 EMA 编码器生成目标，预测原子级与子结构级两个尺度的潜在表示，预训练后微调用于下游性质预测。提供 PyPI 包加载 Hugging Face 上的三个预训练编码器（分子 19M、晶体 1.7M、bio 阶段 ~1.5M PCBA），支持嵌入与自定义微调；仓库另含预训练与论文基准微调脚本（QM9、MatBench、ADMET、冻结探针）。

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

- 提供 molecules/crystals/bio 三个预训练编码器，按名称加载并自动下载权重
- embed 接受 SMILES、ase.Atoms、pymatgen 结构或原子数组输入
- CUDA 上支持 bf16、cuEquivariance 内核与 block 编译，Amperes 以下 GPU 须 fp32
- 仓库含预训练、二阶段 bio 预训练及 QM9/MatBench/ADMET 基准微调脚本

## 适用场景

- 为分子和晶体生成嵌入向量用于下游模型
- 在自己代码中微调编码器配合自定义预测头
- 复现论文的 QM9、MatBench、ADMET 基准
- 在 PCBA 生物测定数据上做二阶段监督预训练

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: Official implementation of **Atom-JEPA: Joint-Embedding Predictive Architecture for 3D Atomistic Systems**.
> L15: Atom-JEPA is a self-supervised pretraining method for 3D atomistic systems.
> L34: alternate as context and target. After pretraining, the context encoder is fine-tuned

## 星数曲线

```mermaid
xychart-beta
    title "khelverskovp/atom-jepa 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 22
    line [16, 17, 18, 19, 20, 21, 21]
```

2026-12-02 16 → 2027-01-01 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `34550dd19473` · [字段定义](../../DATASET.md)*
