# desboisGIT/hematite

⭐ 7 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/desboisGIT/hematite) · [官网](https://desboisgit.github.io/hematite/) · 个人维护

**Blood 语言的 NumPy：受检的 ndarray/张量与梯度库**

为 Blood 编程语言提供 f32/f64 数组（ndarray、张量）的数值计算库，支持切片、广播、统计、线性代数与自动微分；v0.5 加入层、损失、Adam 优化器与 safetensors 权重保存。不依赖 C 代码与 FFI，无需授权能力，形状错误返回可处理的类型化错误。依赖 Blood 0.0.28（pre-alpha）与 Clang 16+，目前仅 CPU 单线程，无 GPU、无整数数组与排序。结果与 NumPy 对照测试，并提供 55 个函数的计时基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- f32/f64 ndarray：切片/视图零拷贝、广播、掩码、argmax
- Graph 自动微分与 conv2d/layer_norm/dropout/Adam 训练小中型网络
- 通过 Blood 的 BLAS 服务做矩阵乘法，可选纯 Blood 或 Accelerate/OpenBLAS 原生后端
- 与 NumPy 交换 .npy 与 safetensors 文件，并提供面向编码 agent 的技能包

## 适用场景

- 在 Blood 项目中做数组运算、统计与线性代数
- 用纯 Blood 训练小型神经网络并保存/加载权重
- 通过 safetensors 与 Python/NumPy 生态交换数据
- 让编码 agent 参照技能包使用该库或参与开发

## 场景标签

 · 领域:开发工具/科学计算库

## 证据(README 行号)

> L8: **NumPy for Blood.** Blood is a programming language. Hematite gives it `f32` and `f64` arrays (ndarrays, tensors)
> L38: |Gradients of your own function|`g.gradient(loss, [weights])?` with a `hematite.Graph`|
> L73: - Train networks with convolution, pooling, layer normalization, dropout, gradient descent and Adam.

## 星数曲线

```mermaid
xychart-beta
    title "desboisGIT/hematite 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2027-01-01 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `fa52db382e97` · [字段定义](../../DATASET.md)*
