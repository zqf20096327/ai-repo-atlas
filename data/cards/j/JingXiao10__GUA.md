# JingXiao10/GUA

⭐ 18 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/JingXiao10/GUA) · [官网](https://arxiv.org/abs/2609.01558) · 个人维护

**PINN 梯度冲突处理的论文官方实现，供研究者复现实验**

ICLR 2027 论文 Gradient-Update Alignment (GUA) 的官方代码库：在优化器变换之后对实际应用的更新做冲突处理，将其投影到当前无冲突锥体，并支持对有状态优化器内部状态的对齐。基于并扩展 ConFIG 官方实现，包含 conflictfree 核心算子库、PINN 训练器（6 个 PDE 方程、6 种梯度手术方法）与 CelebA 多任务训练入口。环境需 Python 3.10、PyTorch 2.12 与 CUDA，参考实验在单张 RTX 4090 上运行。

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

- 对优化器变换后的实际更新做无冲突投影，并支持优化器状态对齐
- 覆盖 6 个 PINN 方程与 6 种梯度手术方法（config/pcgrad/cagrad 等）
- 含 CelebA 多任务实验入口，支持 2–40 个任务数
- 6 个 PDE 基准、2/3 损失分解的可复现实验配置

## 适用场景

- 复现论文中 PINN 无冲突训练的基准实验
- 在现有梯度手术方法上启用 GUA 对齐并比较效果
- 研究优化器状态与梯度冲突交互机制的实验基础

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L37: **Gradient-Update Alignment (GUA)** operates after optimizer transformation.
> L91: Across six PDE benchmarks and two- and three-loss decompositions, GUA eliminates
> L196: conflictfree/                 Core gradient, conflict, and projection operators

## 星数曲线

```mermaid
xychart-beta
    title "JingXiao10/GUA 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-01 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `60b3946e2cb8` · [字段定义](../../DATASET.md)*
