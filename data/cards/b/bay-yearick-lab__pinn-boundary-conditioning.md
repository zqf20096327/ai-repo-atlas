# bay-yearick-lab/pinn-boundary-conditioning

⭐ 3 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/bay-yearick-lab/pinn-boundary-conditioning) · 组织维护

**PINN 边界罚函数条件数理论与可复现实验代码**

PINN 与 DeepONet 中边界软约束的科研复现仓库：给出边界罚参数代价的训练前精确理论（leak 上下界、条件数谷、leak-conditioning 乘积），并提供三种消除边界泄漏的约束执行方案（增广拉格朗日、一致边界罚、提升试空间）。NumPy/SciPy 做精确线性代数，PyTorch 做神经求解实验，101 项自动化校验可在 4 线程 CPU 六分钟内复现论文数字。面向研究 PDE 神经求解器的科研人员。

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

- 训练前预测边界罚权代价的精确 leak 律与乘积上限（中位误差 0.36%）
- 三种消除边界泄漏的机制：增广拉格朗日、一致罚、提升试空间
- 101 项自动化校验（make verify）复现全部结论
- 含物理信息 DeepONet 算子学习实验与 GPU 3D 测试床

## 适用场景

- 复现 PINN 边界罚函数的理论与实验结果
- 为 PDE 神经求解器选择硬约束或软罚方案
- 研究罚函数法的条件数与收敛行为

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: How to predict, before training, what the boundary-loss weight in a physics-informed neural network (PINN) will cos
> L20: The code is NumPy/SciPy for the exact linear algebra and PyTorch for the neural solvers: PDE residuals by autograd 

## 星数曲线

```mermaid
xychart-beta
    title "bay-yearick-lab/pinn-boundary-conditioning 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `29beb18cbe22` · [字段定义](../../DATASET.md)*
