# ahrefs/ocannl

⭐ 120 · OCaml · BSD-2-Clause · 推送 2026-12-24 · [GitHub](https://github.com/ahrefs/ocannl) · [官网](https://ahrefs.github.io/ocannl/docs/) · 组织维护

**OCaml 从零编译的深度学习框架，带自动微分与形状推断**

用 OCaml 编写的编译型深度学习框架，实现反向传播（一阶反向模式自动微分）与形状推断，可将高层表示编译到 for 循环。核心机制包括扩展的 einsum 记法、%op/%cd 两级语法扩展、混合精度双向精度推断，以及用户显式划分编译单元。通过 opam pin 安装，尚未进入 opam 仓库；CUDA/Metal/HIP 后端分别要求对应最低版本，当前 1.2.1 处于 beta 且 README 自述性能低于 torch.compile 与 tinygrad。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 实现反向传播与形状推断的编译型框架，可编译到 for 循环
- 扩展 einsum 记法集成形状推断，支持静态索引与批轴切片
- 混合精度计算与双向精度推断
- 提供 reproducible/performance/approximate 配置档与自动调优调度层

## 适用场景

- 在 OCaml 生态中定义、训练和推理神经网络
- 需要精确控制编译单元与训练步组合的场景
- 学习编译器式深度学习框架的内部实现（文档含端到端编译走查）

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: * A from-scratch, compiled Deep Learning framework.
> L8: * Implements backpropagation (i.e. first-order reverse mode autodiff) and shape inference.

## 星数曲线

```mermaid
xychart-beta
    title "ahrefs/ocannl 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-18", "2026-12-25"]
    y-axis "stars" 117 --> 121
    line [118, 119, 120, 120]
```

2026-11-26 118 → 2026-12-25 120（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `27ff096c8927` · [字段定义](../../DATASET.md)*
