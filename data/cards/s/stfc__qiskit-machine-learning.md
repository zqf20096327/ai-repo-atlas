# stfc/qiskit-machine-learning

⭐ 1,117 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/stfc/qiskit-machine-learning) · [官网](https://stfc.github.io/qiskit-machine-learning/) · 组织维护

**基于 Qiskit 的量子机器学习库，支持核方法与量子神经网络**

构建在 Qiskit SDK 之上的量子机器学习库，提供量子核（FidelityQuantumKernel，可配 QSVC/QSVR 做分类回归）与量子神经网络（EstimatorQNN/SamplerQNN，配套 NeuralNetworkClassifier/Regressor 及 VQC/VQR 高层接口）两类计算构件，可在量子硬件与经典模拟器上运行。通过 TorchConnector 与 PyTorch 集成实现自动微分。由英国 STFC 的 Hartree Centre 维护，pip 安装，PyTorch、Sparse、NLopt 为可选组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 量子核矩阵计算，可组合 QSVC/QSVR 解决分类与回归
- EstimatorQNN 与 SamplerQNN 两类量子神经网络原语
- TorchConnector 与 PyTorch 集成，反向传播涵盖 QNN 梯度
- 兼容经典核方法机器学习算法

## 适用场景

- 在量子硬件或模拟器上做量子核分类/回归实验
- 构建量子-经典混合神经网络并与 PyTorch 训练流程结合
- 量子机器学习教学与概念验证原型

## 场景标签

 · 领域:量子机器学习

## 证据(README 行号)

> L16: Qiskit Machine Learning introduces fundamental computational building blocks, such as Quantum
> L44: The `FidelityQuantumKernel`
> L54: - **`EstimatorQNN`:** Leverages the `Estimator` primitive, combining parametrized quantum circuits with quantum mec

## 星数曲线

```mermaid
xychart-beta
    title "stfc/qiskit-machine-learning 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-06", "2026-12-19", "2026-12-31"]
    y-axis "stars" 1115 --> 1119
    line [1116, 1117, 1118, 1117, 1117]
```

2026-12-01 1,116 → 2026-12-31 1,117（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6e09ac1309da` · [字段定义](../../DATASET.md)*
