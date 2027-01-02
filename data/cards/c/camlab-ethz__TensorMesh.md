# camlab-ethz/TensorMesh

⭐ 247 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/camlab-ethz/TensorMesh) · [官网](https://www.tensor-mesh.com/) · 组织维护

**基于 PyTorch 的可微分有限元 PDE 求解库**

原生构建于 PyTorch 之上的有限元方法（FEM）库，用于求解偏微分方程：弱形式用纯 Python 编写，库负责张量化装配、稀疏线性代数、边界条件与时间积分。支持自动微分与 GPU 加速，端到端可微的 PDE 流水线无需 JIT 编译，采用即时执行便于调试。需要 Python ≥ 3.10 与 PyTorch ≥ 2.0，提供 CPU/GPU 两种 pip 安装栈，示例以 Colab 笔记本形式在浏览器中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 原生且可微分：一行代码将整个 FEM 工作流移到 GPU，autograd 贯穿装配与求解
- 基于 TensorGalerkin 的张量化 Map-Reduce 装配算法，融合为 GPU 内核
- 支持三角形/四面体/棱锥/棱柱单元，以及 Gmsh/VTK/VTKHDF/Exodus II I/O
- 通过伴随库 torch-sla 提供线性、非线性与特征值求解器，支持多后端与多 GPU 分布式

## 适用场景

- 求解 Poisson、热传导、波动、Navier-Stokes 等 PDE
- 通过 autograd 做逆问题求解与拓扑优化
- 为机器学习生成参数化 PDE 数据集
- 训练神经网络最小化 Galerkin 残差（物理信息学习）

## 场景标签

 · 领域:科学计算/数值仿真

## 证据(README 行号)

> L18: TensorMesh is a finite element method (FEM) library built natively on PyTorch.
> L28: - **GPU-native & differentiable.** Built on PyTorch from the ground up. Moving an entire FEM workflow to the GPU ta
> L193: |Feature|FEniCS|scikit-fem|JAX-FEM|torch-fem|**TensorMesh**|

## 星数曲线

```mermaid
xychart-beta
    title "camlab-ethz/TensorMesh 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 237 --> 248
    line [238, 239, 240, 241, 242, 243, 244, 245, 246, 247, 247]
```

2026-12-03 238 → 2027-01-02 247（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `757ce80f05e9` · [字段定义](../../DATASET.md)*
