# pytorch/pytorch

⭐ 106,633 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/pytorch/pytorch) · [官网](https://pytorch.org) · 组织维护

**带 GPU 加速的 Python 张量计算与动态神经网络库**

PyTorch 是一个 Python 包，提供两大功能：带 GPU 加速的张量计算（类 NumPy）与基于 tape 的自动微分深度神经网络。组件包括 torch 张量库、torch.autograd 自动微分、torch.nn 神经网络库、torch.multiprocessing 与 torch.utils。可作为 GPU 版 NumPy 或深度学习研究平台使用。二进制安装经官网 conda/pip 渠道；源码构建需 Python 3.11+、C++20 编译器，CUDA/ROCm/Intel GPU 构建另需对应工具链，并给出 USE_CUDA/USE_ROCM 等开关。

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

- GPU 加速张量计算库，可复用 NumPy/SciPy/Cython 生态
- 基于 tape 的反向模式自动微分，支持动态改变网络行为
- 提供 C/C++ 扩展 API，最小化样板代码
- 构建支持 CUDA、AMD ROCm 与 Intel GPU 后端

## 适用场景

- 把 GPU 张量计算当作 NumPy 替代做科学计算
- 搭建与训练深度神经网络研究模型
- 用 Python 编写自定义神经网络层并用 C/C++ 扩展加速

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: PyTorch is a Python package that provides two high-level features:
> L4: - Tensor computation (like NumPy) with strong GPU acceleration
> L5: - Deep neural networks built on a tape-based autograd system
> L29: - A replacement for NumPy to use the power of GPUs.
> L30: - A deep learning research platform that provides maximum flexibility and speed.

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/pytorch 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 105829 --> 106671
    line [105899, 105933, 105980, 105990, 106024, 106025, 105985, 105988, 105929, 105950, 105979, 106001, 106026, 106090, 106149, 106174, 106204, 106221, 106262, 106299, 106316, 106361, 106415, 106466, 106584, 106601, 106601]
```

2026-12-03 105,899 → 2027-01-02 106,601（+702）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `c8f71412a530` · [字段定义](../../DATASET.md)*
