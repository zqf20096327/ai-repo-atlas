# pymc-devs/ptgp

⭐ 17 · Jupyter Notebook · MIT · 推送 2027-01-01 · [GitHub](https://github.com/pymc-devs/ptgp) · 组织维护

**面向从业者的高斯过程建模库，基于 PyTensor/PyMC**

PTGP 是构建在 PyTensor 符号图与重写系统上的高斯过程库，提供精确 GP、VFE、SVGP（小批量训练）、VFF 等算法，完整核函数库、非高斯似然，并可与 PyMC 分布结合为超参数设置先验，默认 MAP 训练。面向需要灵活 GP 建模的从业者和研究者。提供 AGENTS.md 与 docs/agents/ 等 LLM 可读文档，支持将技能安装到 Claude Code 等编码助手。安装支持 pixi、conda、pip。PyTensor C 后端需 C++ 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 exact GP、VFE、SVGP、VFF 四类模型，覆盖 N<500,000 规模
- 完整核函数库（Matern、Gibbs、WarpedInput、分类核等）与非高斯似然
- 超参数可设 PyMC 先验，默认 MAP 训练
- 附带 LLM 可读的调试文档与可安装的 agent 技能

## 适用场景

- 对数千到数十万条数据做高斯过程回归/分类
- 为超参数设置先验并进行 MAP 训练
- 处理非高斯似然（伯努利、泊松等）的 GP 建模
- 让 AI 编码助手阅读项目文档以调试 GP 训练问题

## 场景标签

 · 领域:机器学习/贝叶斯建模

## 证据(README 行号)

> L3: A Gaussian process library for building GP models that solve real-world problems.
> L9: - **Practical GP algorithms:** exact GP, VFE with collapsed bound, SVGP with minibatch training, VFF (Variational Fo
> L17: Researchers benefit from the underlying design: PTGP is built on PyTensor's symbolic graph and rewrite system, so y

## 星数曲线

```mermaid
xychart-beta
    title "pymc-devs/ptgp 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `31ffb947a45d` · [字段定义](../../DATASET.md)*
