# vlang-science/vsl

⭐ 410 · V · MIT · 推送 2026-12-10 · [GitHub](https://github.com/vlang-science/vsl) · [官网](https://vlang-science.github.io/vsl/) · 组织维护

**面向 V 开发者的纯 V 科学计算库：线性代数、数值方法与 GPU 计算**

VSL 是 V 语言的 AI 与高性能科学计算库，MIT 许可。核心能力覆盖矩阵/向量运算、特征值分解、数值微分/积分/求根、K-means/KNN 聚类分类、FFT、概率分布与 Plotly 风格可视化。默认为无外部依赖的纯 V BLAS/LAPACK 实现，可选接入 OpenBLAS、MPI、OpenCL、Vulkan、CUDA 等后端，通过编译标志切换；张量/autograd/神经网络层由姊妹项目 VTL 承担，VSL 只负责计算原语。安装支持 v install 与 vpkg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 V 实现的 BLAS/LAPACK 例程（gemm/gemv、softmax、LayerNorm），默认路径无外部依赖
- 可选 CUDA（cuBLAS/cuDNN）、Vulkan、OpenCL/VCL 等 GPU 加速后端，以编译标志启用
- 统一的后端分发 API（vsl.compute）供下游库集成
- 内置基准测试覆盖 BLAS Level 1-3 与 LAPACK

## 适用场景

- 在 V 项目中做线性代数求解与特征值分解
- 用 K-means/KNN 做聚类与分类任务
- 通过编译标志接入 CUDA/Vulkan 后端加速数值计算
- 运行内置基准测试评估 BLAS/LAPACK 性能

## 场景标签

 · 领域:科学计算/数值库

## 证据(README 行号)

> L39: VSL is a V library for AI and high-performance scientific computing.
> L105: VSL is a comprehensive Scientific Computing Library offering a rich ecosystem of
> L167: For neural networks, use VTL: VSL owns the

## 星数曲线

```mermaid
xychart-beta
    title "vlang-science/vsl 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 409 --> 411
    line [410, 410]
```

2026-12-10 410 → 2026-12-11 410（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ec054f8def5d` · [字段定义](../../DATASET.md)*
