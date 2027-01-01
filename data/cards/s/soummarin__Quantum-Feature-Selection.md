# soummarin/Quantum-Feature-Selection

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-12-05 · [GitHub](https://github.com/soummarin/Quantum-Feature-Selection) · 个人维护

**用量子启发 QAOA 做特征选择的科研实验项目**

将特征选择形式化为 QUBO 问题，用 NumPy 从门级实现 QAOA 电路求解，在 WDBC 数据集（30→8 候选特征中选 4 个）上验证：与精确枚举、模拟退火、MI top-k、RFE、穷举 wrapper 及随机基线在同一数据/划分/分类器下对比，含深度、优化器、shots、噪声等消融实验与 38 个单元测试。README 明确声明仅在经典 CPU 模拟器运行，未用 Qiskit/量子硬件，也未声称量子优势；附可选但未验证的 Qiskit 后端。面向量子优化与特征选择方向的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- QUBO 建模 + 门级 NumPy 实现的 QAOA 电路（状态向量与密度矩阵噪声模拟）
- 与精确枚举、模拟退火、MI、RFE、穷举 wrapper、随机基线的受控对比实验
- 含噪声模型、多种优化器（COBYLA/Nelder–Mead/Powell/SPSA）与深度/shots 扫描
- 实验可复现：种子固定，重跑可逐位复现科学数字

## 适用场景

- 研究 QAOA 在组合优化/特征选择中的行为与收敛性
- 复现 QUBO 特征选择的经典 vs 量子启发求解对比
- 作为量子启发优化的教学/参考实现阅读源码

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A self-contained research project that formulates **feature selection as a QUBO**, solves it with an **explicitly im
> L11: Q-Select asks which `k = 4` of 8 candidate features (pre-selected from the 30 WDBC features) maximise relevance to 

## 星数曲线

```mermaid
xychart-beta
    title "soummarin/Quantum-Feature-Selection 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `99044edceeb9` · [字段定义](../../DATASET.md)*
