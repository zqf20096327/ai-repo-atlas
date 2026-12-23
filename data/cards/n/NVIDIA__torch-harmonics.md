# NVIDIA/torch-harmonics

⭐ 736 · Jupyter Notebook · BSD-3-Clause · 推送 2026-12-16 · [GitHub](https://github.com/NVIDIA/torch-harmonics) · 组织维护

**PyTorch 球面可微信号处理库，含球谐变换与算子层**

以 torch.nn.Module 形式提供球面上的可微信号处理与机器学习组件：标量/向量球谐正反变换（可独立截断 lmax/mmax）、谱卷积、DISCO 局部卷积、球面注意力（全局与测地邻域）、重采样/积分/高斯随机场，以及全部层的分布式版本（2D 进程网格按经纬度切分）。最初为实现 Spherical Fourier Neural Operators 而编写，也用于可微 PDE 求解器。支持多种球面网格（equiangular、Fejér-1、Legendre-Gauss、Lobatto、梯形、HEALPix）及径向乘积网格。需要 Python 3.11+ 与 PyTorch 2.9+；旧版本组合无预编译 wheel，需源码编译或使用 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 球谐正反变换、谱卷积、DISCO 卷积与球面注意力均以可微 torch.nn.Module 提供
- 支持 6 种球面网格及径向乘积网格，所有层通用
- torch_harmonics.distributed 提供每层的 2D 进程网格分布式版本
- 提供 pypi.nvidia.com 的 CUDA 预编译 wheel、PyPI CPU-only wheel、源码编译与 Docker 四种途径

## 适用场景

- 为球面数据（气象/气候等）构建神经网络算子与可微 PDE 求解器
- 在球面网格上做可微的正反球谐变换与谱运算
- 以模型并行方式在大规模 GPU 集群上分布式训练球面模型

## 场景标签

 · 领域:科学计算/机器学习库

## 证据(README 行号)

> L16: torch-harmonics implements differentiable signal processing and machine learning on the sphere in PyTorch. The pack
> L22: - **Spherical harmonic transforms**: scalar and vector, forward and inverse (`RealSHT`, `InverseRealSHT`, `RealVect
> L34: torch-harmonics requires Python 3.11 or newer and PyTorch 2.9 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/torch-harmonics 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-22", "2026-12-23"]
    y-axis "stars" 728 --> 737
    line [729, 731, 733, 734, 735, 734, 735, 736, 736]
```

2026-11-24 729 → 2026-12-23 736（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8ba136f5024c` · [字段定义](../../DATASET.md)*
