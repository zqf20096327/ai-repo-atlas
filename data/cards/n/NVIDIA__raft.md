# NVIDIA/raft

⭐ 1,059 · Cuda · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA/raft) · [官网](https://docs.nvidia.com/raft/) · 组织维护

**给开发者提供 CUDA 加速的机器学习与信息检索基础算法库**

RAFT 是 NVIDIA 出品的 C++ 头文件模板库（含可选共享库），提供机器学习、数据挖掘与信息检索中常用的基础算法与原语：稠密/稀疏线性代数、矩阵分解、聚类、距离计算、采样统计、组合优化求解器及多节点多 GPU 基础设施。另提供 pylibraft 与 raft-dask 两个 Python 包，输出数组与 CuPy/Numba/PyTorch/cuDF 等库零拷贝互操作。定位为底层积木，面向数据源提供者与应用开发者，官方说明不面向数据科学家做探索分析。通过 conda/pip 安装，依赖 CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CUDA 加速的稠密/稀疏线性代数、距离计算、聚类与统计原语
- C++ header-only 模板库加可选共享库，另有 pylibraft 与 raft-dask Python 包
- 输出数组支持 __cuda_array_interface__ 与 DLPack，可与 CuPy/PyTorch/JAX 互操作
- 支持多节点多 GPU 分布式通信基础设施

## 适用场景

- 为 GPU 应用提供最近邻搜索与向量距离计算积木
- 在 C++ 或 Python 项目中复用高性能线性代数与统计原语
- 基于 Dask 构建多节点多 GPU 分布式算法

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: RAFT contains fundamental widely-used algorithms and primitives for machine learning and data mining. The algorithm
> L35: RAFT is a C++ header-only template library with an optional shared library that
> L47: RAFT contains low-level primitives for accelerating applications and workflows. Data source providers and applicati

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/raft 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1052 --> 1060
    line [1053, 1054, 1055, 1056, 1057, 1058, 1059, 1059]
```

2026-11-13 1,053 → 2026-12-12 1,059（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `dc687703c899` · [字段定义](../../DATASET.md)*
