# Deepity-HQ/Deepity

⭐ 25 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Deepity-HQ/Deepity) · [官网](https://deepity.dev) · 组织维护

**用 Python 接口训练预测编码神经网络的新兴 C++/CUDA 引擎**

用于构建和训练预测编码网络（PCN）的引擎：核心以 C++ 实现（SIMD、Intel MKL 或 OpenBLAS 内核），提供 NVIDIA GPU 的 CUDA 后端，并通过 pydeepity Python 包暴露接口。实现 SimplePCN、DKPPCN、FullPCN 及卷积变体等多种网络类型，学习信号基于各层局部预测误差而非全局反向传播。安装支持 PyPI 预编译 wheel（Linux/Windows，Python 3.11-3.13）或从源码构建（需 CMake、C++20 编译器等）。README 声明当前为 beta，CUDA 后端较新仍有边界情况在处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- C++ 内核（SIMD/MKL/OpenBLAS）加 CUDA 后端，Python 包接口
- 多种 PCN 变体：SimplePCN、DKPPCN、FullPCN 及卷积版本
- 局部学习信号，不存储反向计算图
- MNIST 等基准的原始日志与命令在仓库内可复现

## 适用场景

- 训练 MNIST/ImageNet 上的预测编码网络实验
- 研究局部学习规则与反向传播的深度扩展性差异
- 为神经形态/边缘硬件方向做预测编码研究

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L19: Deepity is an engine for building and training these networks quickly:
> L5: **A fast C++ / CUDA engine for training neural networks with predictive coding, a brain-inspired alternative to back
> L22: - **A Python package** (`pip install pydeepity`, `import deepity`) so you can define and train networks in a few li

## 星数曲线

```mermaid
xychart-beta
    title "Deepity-HQ/Deepity 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-27 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `81d087e9819a` · [字段定义](../../DATASET.md)*
