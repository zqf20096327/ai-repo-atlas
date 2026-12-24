# pytorch/pytorch

⭐ 106,299 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/pytorch/pytorch) · [官网](https://pytorch.org) · 组织维护

**Python 张量计算与动态神经网络库，支持 GPU 加速**

PyTorch 是一个 Python 包，提供带 GPU 加速的张量计算（类似 NumPy）和基于 tape 的自动求导神经网络系统。组件包括 torch 张量库、torch.autograd 自动微分、torch.nn 神经网络库、torch.multiprocessing 和 DataLoader 等工具。官方定位为 GPU 版 NumPy 替代品与深度学习研究平台。安装可用 pip/conda 二进制包，或从源码编译（需 Python 3.11+、C++20 编译器），支持 NVIDIA CUDA、AMD ROCm 与 Intel GPU 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 8,327 位贡献者
- 涨星:近 1 天 **+27**(自 20261016 起算)
- 安装:pypi 包 `dev` 月下载 1

## 能力要点

- 带 GPU 加速的张量计算库，CPU/GPU 张量运算与切片、线性代数等例程
- 基于反向模式自动微分的动态神经网络构建方式
- Python 优先设计，支持 Python/C++ 扩展 API
- 编译时可选择 CUDA、ROCm、Intel GPU 后端

## 适用场景

- 作为 GPU 加速的 NumPy 替代做科学计算
- 构建和训练深度神经网络模型
- 用 Python/C++ 编写自定义神经网络层

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: PyTorch is a Python package that provides two high-level features:
> L4: - Tensor computation (like NumPy) with strong GPU acceleration
> L5: - Deep neural networks built on a tape-based autograd system

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/pytorch 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 105639 --> 106359
    line [105699, 105754, 105785, 105768, 105706, 105747, 105814, 105899, 105933, 105980, 105990, 106024, 106025, 105985, 105988, 105929, 105950, 105979, 106001, 106026, 106090, 106149, 106174, 106204, 106221, 106262, 106299]
```

2026-11-25 105,699 → 2026-12-24 106,299（+600）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b44ecd6963b0` · [字段定义](../../DATASET.md)*
