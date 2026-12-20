# alexshtf/torchcurves

⭐ 76 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/alexshtf/torchcurves) · [官网](https://torchcurves.readthedocs.io/en/stable/) · 个人维护

**PyTorch 可微参数曲线库：为特征构建可学习曲线层**

提供向量化、可微分的参数曲线层（B-Spline 与 Legendre 基），每个数值特征对应一条带可学习系数的曲线，一次前向调用把批量标量映射到各自曲线上。通过自定义 autograd 保证梯度回传，内部用 Clenshaw 递推与 Cox-De Boor 算法求数值。支持输入映射将无界域压缩到紧区间，Legendre 曲线可用梯度检查点节省显存。典型用途包括连续嵌入、单调函数建模和 Kolmogorov-Arnold 网络。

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

- 支持 B-Spline 与 Legendre 两种基参数化的可微曲线层
- 自定义 autograd 与向量化运算，支持批量多曲线求值
- 内置 rational/arctan/clamp 等 input_map 处理无界输入
- Legendre 曲线提供 checkpoint_segments 显存/算力折衷选项

## 适用场景

- 给数值特征构建可学习的连续嵌入层
- 用单调 B-spline 系数建模广告竞价胜率等单调关系
- 用 B-spline 或 Legendre 基搭建 KAN 网络

## 场景标签

 · 领域:机器学习/深度学习组件库

## 证据(README 行号)

> L8: A PyTorch library for _vectorized_ and _differentiable_ parametric curves with learnable coefficients. Give each num
> L14: We support curves parametrized by the B-Spline and Legendre bases, with various modifications to support unbounded 

## 星数曲线

```mermaid
xychart-beta
    title "alexshtf/torchcurves 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-11-21 76 → 2026-12-20 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dc544d25a15e` · [字段定义](../../DATASET.md)*
