# Jim137/qkan

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Jim137/qkan) · [官网](https://qkan.jimq.cc) · 个人维护

**研究者用的量子启发 KAN 的 GPU 优化 PyTorch 实现**

论文《Quantum Variational Activation Functions Empower Kolmogorov-Arnold Networks》的官方 PyTorch 实现库，支持前/后激活处理、分组 QVAF、节点可视化与剪枝、层扩展。提供多套量子线路求解器（exact/flash/cute/cutile/flydsl/cutn/mlx/qiskit/cudaq/qml），覆盖 NVIDIA、AMD 与 Apple 芯片 GPU，并支持 BF16/FP8 混合精度、专用优化器、激活检查点与 CUDA graph 推理加速。安装方式为 pip，文档与示例齐全；AMD 路径需系统预装 ROCm 7.x。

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

- 多求解器架构覆盖 NVIDIA/AMD/Apple GPU 及 CPU
- BF16/FP8 混合精度与 QKAN 专用优化器
- 激活检查点、Triton 融合 epilogue、CUDA graph 推理加速
- 提供函数拟合、分类、生成建模等示例

## 适用场景

- 在 GPU 上训练量子启发 KAN 做函数拟合或分类
- 在 Apple silicon 上用 MLX 求解器加速 KAN 训练
- 研究不同 QVAF ansatz 与求解器的精度/性能取舍

## 场景标签

 · 领域:机器学习/科研

## 证据(README 行号)

> L23: We provide a PyTorch implementation of QKAN with:
> L100: |Case|Device|Recommended solver|Why|Notes|
> L107: |Apple silicon Macs|Apple GPU|`mlx`|MLX fused Metal kernels; zero-copy buffer sharing with `mps`|`pip install qkan

## 星数曲线

```mermaid
xychart-beta
    title "Jim137/qkan 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-26"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-27 32 → 2026-12-26 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f1e67b094766` · [字段定义](../../DATASET.md)*
