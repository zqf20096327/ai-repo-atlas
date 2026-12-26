# alexshtf/torchcurves

⭐ 76 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/alexshtf/torchcurves) · [官网](https://torchcurves.readthedocs.io/en/stable/) · 个人维护

**给 PyTorch 开发者的可微参数曲线库（B样条/勒让德）**

基于 PyTorch 的参数化可微曲线库，支持 B-Spline 与 Legendre 基，系数可学习，按特征批量向量化求值（Y = curves(X)）。通过自定义 autograd 保证梯度传播，内部用 Clenshaw 递归与 Cox-DeBoor 算法。面向把数值特征映射为连续嵌入、构造形状受限（如单调）函数、或搭建 Kolmogorov-Arnold 网络的开发者。要求 Python 3.12+ 与 PyTorch 2.9+，提供文档站、示例 notebook 与 pytest-benchmark 性能基准，附论文引用条目。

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

- 支持 B-Spline 与 Legendre 基的可微参数曲线，自定义 autograd 保证梯度流动
- 向量化实现批量/多曲线求值，提供 Legendre 梯度检查点以内存换计算
- 内置 input_map 输入映射（rational/arctan/clamp 预设、自定义映射）支持无界域
- 附带 pytest-benchmark 基准，与 SciPy/NumPy/EfficientKAN 的对比实验可复现

## 适用场景

- 给数值特征学习连续嵌入表示
- 在线广告场景拟合单调的出价-胜率函数
- 搭建基于 B 样条或勒让德多项式的 KAN 网络

## 场景标签

 · 领域:机器学习/深度学习组件库

## 证据(README 行号)

> L8: A PyTorch library for _vectorized_ and _differentiable_ parametric curves with learnable coefficients. Give each num
> L34: - **Differentiable**: Custom autograd function ensures gradients flow properly through the curve evaluation.
> L96: A KAN [1] based on the B-spline basis, along the lines of the original paper:

## 星数曲线

```mermaid
xychart-beta
    title "alexshtf/torchcurves 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-11-27 76 → 2026-12-26 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0253d5bed378` · [字段定义](../../DATASET.md)*
