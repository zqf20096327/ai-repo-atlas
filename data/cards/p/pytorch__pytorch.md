# pytorch/pytorch

⭐ 105,988 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/pytorch/pytorch) · [官网](https://pytorch.org) · 组织维护

**给深度学习研究者/开发者的 GPU 张量计算与神经网络训练库**

PyTorch 是一个 Python 包，提供两类核心能力：带 GPU 加速的张量计算（类 NumPy）和基于 tape 的自动微分动态神经网络系统。组件包括 torch 张量库、torch.autograd 自动微分、torch.nn 神经网络库、torch.multiprocessing 与 DataLoader 等。支持 NVIDIA CUDA、AMD ROCm、Intel GPU 等后端；通过 pip/conda 安装二进制包，也可按源码方式构建，源码构建需 C++20 编译器、Python 3.11+ 并可选装 CUDA/cuDNN 等依赖。面向深度学习研究者与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 带 GPU 加速的张量计算库，组件含 torch/autograd/nn/utils
- 基于 tape 的反向模式自动微分，支持动态计算图
- 支持 CUDA、ROCm、Intel GPU 多后端与 CPU-only 构建
- 提供 Python 与 C/C++ 扩展 API

## 适用场景

- 作为 GPU 版 NumPy 做科学计算
- 搭建与训练深度神经网络模型
- 用 Python/C++ 编写自定义神经网络层

## 场景标签

`模型训练` `推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: PyTorch is a Python package that provides two high-level features:
> L23: |**torch.nn**|A neural networks library deeply integrated with autograd designed for maximum flexibility|
> L109: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/pytorch 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 105415 --> 106080
    line [105470, 105487, 105529, 105582, 105803, 105667, 105711, 105757, 105774, 105828, 105699, 105754, 105785, 105768, 105706, 105747, 105814, 105899, 105933, 105980, 105990, 106024, 106025, 105985, 105988]
```

2026-11-13 105,470 → 2026-12-12 105,988（+518）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `ea2672c40112` · [字段定义](../../DATASET.md)*
