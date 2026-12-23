# vlang-science/vsl

⭐ 412 · V · MIT · 推送 2026-12-20 · [GitHub](https://github.com/vlang-science/vsl) · [官网](https://vlang-science.github.io/vsl/) · 组织维护

**V 语言科学计算库：线性代数、数值方法与经典 ML，支持 GPU 加速**

VSL 是面向 AI 与高性能科学计算的 V 语言库，模块覆盖线性代数（特征分解、线性求解器）、数值方法（微分、积分、求根）、经典机器学习（K-means、KNN、回归）、FFT/统计、绘图与 HDF5 数据 I/O。提供纯 V 实现的 BLAS/LAPACK 例程，并可通过编译标志接入 OpenBLAS、MPI、OpenCL、Vulkan、CUDA（cuBLAS/cuDNN）等可选后端。默认 CPU 路径无需外部依赖；张量/autograd/神经网络层由姊妹项目 VTL 承担。通过 v install、vpkg 或 Docker 模板安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 V 实现的 BLAS/LAPACK 例程，默认路径无外部依赖
- 可选 CUDA/Vulkan/OpenCL/OpenBLAS 等 GPU 与优化后端（编译标志启用）
- 经典 ML：K-means 聚类、KNN 分类、回归与 NLP 工具
- 统一计算调度入口 vsl.compute 与各后端状态表

## 适用场景

- 在 V 项目中做矩阵运算、特征分解与线性方程求解
- 数值微分、积分与求根等科学计算任务
- 经典机器学习（聚类、KNN、回归）的原型实现
- 通过 OpenCL/CUDA/Vulkan 后端加速计算密集型运算

## 场景标签

 · 领域:科学计算/数值库

## 证据(README 行号)

> L61: VSL is a V library for AI and high-performance scientific computing.
> L127: VSL is a comprehensive Scientific Computing Library offering a rich ecosystem of
> L136: - **Machine Learning**: Clustering algorithms (K-means), classification (KNN),

## 星数曲线

```mermaid
xychart-beta
    title "vlang-science/vsl 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-21", "2026-12-23"]
    y-axis "stars" 409 --> 413
    line [410, 411, 412, 412]
```

2026-12-10 410 → 2026-12-23 412（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `73d06dac8c7b` · [字段定义](../../DATASET.md)*
