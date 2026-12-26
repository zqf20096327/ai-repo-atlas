# sihem-gherissi/mini-autograd

⭐ 4 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/sihem-gherissi/mini-autograd) · 个人维护

**零依赖反向传播自动微分引擎与 MLP 工具包**

提供标量（Value）与 NumPy 张量（Tensor）两种反向模式自动微分引擎，附带神经网络基础组件（Module/Neuron/Layer/MLP/Linear）、SGD 与 Adam 优化器、中心有限差分梯度校验、标量与张量性能基准，以及按梯度符号着色、按幅值缩放边宽的交互式计算图可视化页面。零第三方依赖（运行示例需 NumPy），以 Python 包形式提供，通过 unittest 与 benchmark 脚本验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标量与 NumPy 张量双引擎的反向模式自动微分
- SGD（含动量）与 Adam 优化器，同时支持 Value 与 Tensor
- 中心有限差分梯度校验（eps=1e-6, tol=1e-6）
- 交互式 SVG 计算图可视化，按梯度符号着色、按幅值缩放边宽

## 适用场景

- 从零实现并理解反向传播与计算图机制
- 训练小型 MLP（如 XOR、回归任务）
- 用有限差分校验自实现的梯度计算
- 可视化网络的计算图与梯度流向

## 场景标签

 · 领域:机器学习/教学工具

## 证据(README 行号)

> L6: Scalar and NumPy Tensor reverse-mode automatic differentiation engine, neural network primitives, central finite-dif
> L19: - NumPy Tensor engine (`Tensor` in `tensor.py`): `matmul` (`@`), broadcasting-aware `_unbroadcast`, `sum`, `mean`, 
> L20: - Neural networks (`nn.py`): `Module`, `Neuron`, `Layer`, `MLP`, `TensorLinear`, `TensorMLP`, `mse_loss`, `tensor_m

## 星数曲线

```mermaid
xychart-beta
    title "sihem-gherissi/mini-autograd 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `23f6546128a6` · [字段定义](../../DATASET.md)*
