# pytorch/pytorch

⭐ 106,001 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/pytorch/pytorch) · [官网](https://pytorch.org) · 组织维护

**为研究者与开发者提供 GPU 加速张量计算与动态神经网络**

PyTorch 是一个 Python 深度学习库，提供两大高层特性：带 GPU 加速的张量计算（类似 NumPy）与基于 tape 的自动微分动态神经网络。组件包括 torch 张量库、torch.autograd 反向自动微分、torch.nn 神经网络库、torch.multiprocessing 与 DataLoader 等。安装可通过官网提供的 conda/pip 二进制包，或从源码构建（需 Python 3.11+、C++20 编译器、约 10GB 磁盘空间，可选 CUDA/ROCm/Intel GPU 支持）。面向深度学习研究平台与需要 GPU 加速张量运算的场景。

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

- 带 GPU 加速的张量计算库，可作 NumPy 的 GPU 替代使用
- 基于反向模式自动微分的动态神经网络构建方式
- 支持 CUDA、AMD ROCm、Intel GPU 多种后端编译
- 与 NumPy/SciPy/Cython 等 Python 生态包深度集成

## 适用场景

- 训练和部署深度学习模型
- 需要 GPU 加速的张量与科学计算
- 编写自定义神经网络层与扩展模块
- 在 NVIDIA Jetson 平台上运行深度学习任务

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: PyTorch is a Python package that provides two high-level features:
> L4: - Tensor computation (like NumPy) with strong GPU acceleration
> L5: - Deep neural networks built on a tape-based autograd system

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/pytorch 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 105538 --> 106069
    line [105582, 105803, 105667, 105711, 105757, 105774, 105828, 105699, 105754, 105785, 105768, 105706, 105747, 105814, 105899, 105933, 105980, 105990, 106024, 106025, 105985, 105988, 105929, 105950, 105979, 106001]
```

2026-11-17 105,582 → 2026-12-16 106,001（+419）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `6b4db2c7ef90` · [字段定义](../../DATASET.md)*
