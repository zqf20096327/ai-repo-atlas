# rasidi3112/Quantum-Machine-Learning

⭐ 146 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rasidi3112/Quantum-Machine-Learning) · 个人维护

**量子核SVM与混合VQC的可复现基准研究代码**

一篇可复现性研究论文的配套代码：在小规模二分类任务（moons、circles、乳腺癌数据集）上，以相同调参预算对比混合变分量子分类器（VQC）、量子核支持向量机（QSVM，含固定/调优/自适应 ZZ 核与角度核）与经典模型（RBF-SVM、MLP、逻辑回归），输出 30 个种子的均值±标准差结果表格与图。第 4 版修正了 v3 中核矩阵全为 1/16 的 bug 并撤回部分结论。提供统一 CLI 运行训练、评估、报告与完整研究复现流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种模型在 3 个数据集上以统一协议对比，30 种子报告均值±标准差
- 修正 v3 QSVM 核矩阵 bug 并撤回相应结论，附论文对齐文档
- CLI 支持单模型训练/评估、表格图表重建与完整研究复现，中断可续
- Linux 第二平台验证：810 次离线运行中 806 次结论一致

## 适用场景

- 复现或核对量子机器学习基准实验的结果
- 在相同协议下对比 VQC 与量子核方法及经典基线
- 研究特征尺度对 ZZ 核方法稳定性的影响

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L13: This repository benchmarks two quantum machine learning models on small binary classification tasks, against
> L19: It is the companion code of *Reproducible Benchmarks Reveal Feature-Scale Sensitivity of Quantum Kernel Methods and
> L132: Interrupted stages resume. The two studies took 1.2 and 1.3 hours with six processes on an Apple M1.

## 星数曲线

```mermaid
xychart-beta
    title "rasidi3112/Quantum-Machine-Learning 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 142 --> 147
    line [143, 144, 146, 146]
```

2026-12-24 143 → 2027-01-01 146（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `38fbb57624e9` · [字段定义](../../DATASET.md)*
