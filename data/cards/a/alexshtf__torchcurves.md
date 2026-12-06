# alexshtf/torchcurves

⭐ 76 · Python · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/alexshtf/torchcurves) · [官网](https://torchcurves.readthedocs.io/en/stable/) · 个人维护

**给 PyTorch 开发者提供可微参数曲线层，构建连续嵌入、形状受限模型或 KAN**

一个 PyTorch 库，提供向量化、可微分的参数曲线层（B-Spline 与 Legendre 基），系数可学习；通过 Y = curves(X) 将批量标量映射为其特征曲线上的点。支持自定义 autograd、Clenshaw/Cox-DeBoor 数值算法、多种无界域输入映射（rational/arctan/clamp）与 Legendre 梯度检查点。要求 Python 3.12+ 与 PyTorch 2.9+，面向需要曲线参数化的模型构建者，附文档站点、示例笔记本、基准测试与引用条目。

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

- B-Spline 与 Legendre 两种参数基，系数可学习且可外部生成
- 自定义 autograd 函数保证梯度正确回传，向量化批量计算
- 多种 input_map 处理无界域，支持自定义映射函数
- Legendre 曲线支持 checkpoint_segments 换计算省内存

## 适用场景

- 给数值特征构建连续嵌入并接入下游网络
- 广告竞价中建模单调递增的胜率函数
- 构建基于 B 样条或 Legendre 多项式的 KAN 网络

## 场景标签

 · 领域:机器学习/深度学习组件库

## 证据(README 行号)

> L8: A PyTorch library for _vectorized_ and _differentiable_ parametric curves with learnable coefficients. Give each num
> L14: We support curves parametrized by the B-Spline and Legendre bases, with various modifications to support unbounded 

## 星数曲线

```mermaid
xychart-beta
    title "alexshtf/torchcurves 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-12-06"]
    y-axis "stars" 68 --> 77
    line [69, 71, 72, 74, 76, 76]
```

2026-11-06 69 → 2026-12-06 76（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9618a14f2243` · [字段定义](../../DATASET.md)*
