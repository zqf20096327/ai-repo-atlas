# gl00mt1t4n/bloodspark

⭐ 63 · Quint · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gl00mt1t4n/bloodspark) · 个人维护

**Blood 语言的张量、自动微分与神经网络库**

用 Blood 语言实现的张量、反向模式自动微分与神经网络库，不依赖 Python、C 或外部 BLAS。核心机制：扁平 StoragePool 的 arena 内存分配，权重常驻而每步激活/梯度以 O(1) 重置，支持 @budget(max_heap_allocs: 0) 的训练步骤；strided N-D 张量支持零拷贝视图操作；AVX2 SIMD 内核实现 FMA 矩阵乘法与 exp/softmax。v0.1.0 仅覆盖单线程 CPU 的稠密张量运算与 MLP，尚无 Conv2d、注意力层、半精度或 GPU 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每步 0 堆分配的 arena 内存模型（StoragePool + O(1) 梯度重置）
- 基于 AVX2 SIMD 的 FMA 矩阵乘法与融合 cross-entropy/MSE 内核
- 显式能力声明：checkpoint 读写与随机初始化需 --caps Fs,Random
- 与 PyTorch/NumPy 的数值一致性测试（tests/parity）

## 适用场景

- 在 Blood 项目中训练小型 MLP（如回归拟合、MNIST 分类器）
- 需要每步零堆分配的确定性训练循环
- 以 BSPK 格式保存与加载模型 checkpoint

## 场景标签

 · 领域:机器学习框架/张量计算库

## 证据(README 行号)

> L7: A tensor, autograd, and neural network library written in Blood, with no Python, C, or external BLAS dependencies.
> L11: - **Reverse-mode autograd & SIMD.** Pre-allocated Wengert tape and gradient store backed by `std.simd` AVX2 kernels
> L78: `v0.1.0` covers single-threaded CPU (`f32` / `f64`) dense tensor operations and MLPs. It does not yet include `Conv

## 星数曲线

```mermaid
xychart-beta
    title "gl00mt1t4n/bloodspark 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 66
    line [30, 51, 63]
```

2026-12-30 30 → 2027-01-01 63（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `64bc0a418eb1` · [字段定义](../../DATASET.md)*
