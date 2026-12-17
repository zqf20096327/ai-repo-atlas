# fangwei123456/spikingjelly

⭐ 2,202 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/fangwei123456/spikingjelly) · [官网](https://spikingjelly.readthedocs.io) · 组织维护 · 中文 README

**基于 PyTorch 的脉冲神经网络（SNN）深度学习框架**

SpikingJelly 是构建在 PyTorch 之上的 SNN 框架，提供脉冲神经元、代理梯度等组件与预定义模型，支持大规模训练与推理。关键机制包括：ANN2SNN 转换、Torch/Triton/原生 CUDA 算子自动选择、脉冲压缩的省内存训练与实验性多 GPU 分布式执行；内置 14 个脉冲神经形态数据集（如 CIFAR10-DVS、DVS128 Gesture），并提供 NIR/Lava/灵汐硬件的模型导出接口。安装要求 Python>=3.11、Torch>=2.6，原生 CUDA 扩展为可选构建。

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

- PyTorch 原生 SNN 组件：脉冲神经元、代理梯度、ANN2SNN 转换
- Torch/Triton/可选原生 CUDA 算子按设备与执行路径自动选择
- 14 个事件/神经形态数据集支持原始事件与帧表示
- NIR、Lava、灵汐神经形态硬件的导出与部署接口

## 适用场景

- 训练脉冲神经网络做事件相机数据分类
- 把已训练的 ANN 模型转换为 SNN
- 将 SNN 模型导出到神经形态芯片或其他框架
- 对 SNN 做 FLOPs/SynOps/能耗估算分析

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: SpikingJelly is a PyTorch-native framework for spiking neural networks (SNNs), with support for large-scale SNN tra
> L72: |SNN modeling|Activation-based SNN components: spiking neurons, surrogate gradients, stateful and stateless modules
> L187: The main institutions behind SpikingJelly are Multimedia Learning Group, Institute of Digital Media (NELVT), Pekin

## 星数曲线

```mermaid
xychart-beta
    title "fangwei123456/spikingjelly 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2185 --> 2201
    line [2186, 2187, 2186, 2187, 2188, 2187, 2188, 2189, 2190, 2191, 2192, 2194, 2197, 2198, 2199, 2200, 2200]
```

2026-11-18 2,186 → 2026-12-17 2,200（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0154487904b5` · [字段定义](../../DATASET.md)*
