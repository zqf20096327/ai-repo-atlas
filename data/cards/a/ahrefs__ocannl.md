# ahrefs/ocannl

⭐ 120 · OCaml · BSD-2-Clause · 推送 2027-01-01 · [GitHub](https://github.com/ahrefs/ocannl) · [官网](https://ahrefs.github.io/ocannl/docs/) · 组织维护

**OCaml 编译型深度学习框架：自动微分+形状推断**

从零构建的编译型深度学习框架，实现反向传播（一阶反向模式自动微分）与形状推断。以 OCaml 库与 ppx 语法扩展（%op/%cd）提供，可将代码编译为例程直至 for 循环，支持混合精度与双向精度推断、扩展版 einsum 记法与静态索引。尚未进入 opam 仓库，需通过 opam pin 安装；CUDA/Metal/HIP 后端各有版本要求。README 自述性能慢于 torch.compile 与 tinygrad。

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

- 实现反向传播自动微分与形状推断，可编译到 for 循环
- 扩展版 einsum 记法与形状推断集成，支持静态批索引
- 支持混合精度计算与双向精度推断
- 提供 CUDA、Metal、HIP（ROCm）后端与自动调优调度层

## 适用场景

- 用 OCaml 编写并训练神经网络模型
- 需要静态形状检查的张量程序开发
- 在 CUDA/Metal/AMD GPU 上编译执行训练与推理计算

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: * A from-scratch, compiled Deep Learning framework.
> L8: * Implements backpropagation (i.e. first-order reverse mode autodiff) and shape inference.
> L10:  * OCANNL starts with a high-level representation, but can compile everything down to `for` loops.

## 星数曲线

```mermaid
xychart-beta
    title "ahrefs/ocannl 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-02"]
    y-axis "stars" 118 --> 121
    line [119, 120, 120]
```

2026-12-03 119 → 2027-01-02 120（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4a3b8933d4e6` · [字段定义](../../DATASET.md)*
