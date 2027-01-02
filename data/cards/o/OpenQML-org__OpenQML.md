# OpenQML-org/OpenQML

⭐ 307 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OpenQML-org/OpenQML) · [官网](https://openqml.org) · 组织维护

**量子机器学习 Python 库：量子态 AI、混合训练与电路互操作**

OpenQML 是一个用于量子 AI 研究的 Python 库，包含四个模块：quantumai 将文本编码为量子态、以 MPS 作为可训练权重；qml/autodiff 提供可嵌入 PyTorch/JAX/Flax 的参数化量子层与梯度工具；finance 提供组合优化与期权定价；ir/interop 支持电路在 Qiskit、PennyLane、Cirq、OpenQASM 3 间的导出与等价性验证。核心安装仅依赖 NumPy/SciPy/packaging/psutil，CPU 扩展与 CUDA 后端为可选，子包按需懒加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 量子态原生 AI：文本编码为量子态、MPS 状态作为权重、Born-rule 读出
- 量子层可嵌入 PyTorch/JAX/Flax 并统一训练，含自然梯度等几何优化器
- 电路 IR 跨 Qiskit/PennyLane/Cirq/OpenQASM 3 导出与语义等价验证
- 多后端模拟路由（statevector/密度矩阵/张量网络/Clifford 等）与 ZNE、PEC 等误差缓解

## 适用场景

- 在自己的文本或向量数据上训练量子态分类/序列模型
- 在现有深度学习模型中插入参数化量子层做混合训练
- 将一套符号电路转换并验证到多个量子框架
- 用量子幅度估计与定价器做量化金融研究

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: OpenQML (Open Quantum Machine Learning) is a Python library for native quantum-state AI, quantum-classical hybrid de
> L36: We pioneered a research and development approach to native quantum AI in which text is encoded directly into quantu
> L54: `NativeQuantumStateAI` encodes text or numeric vectors into normalized `n`-qubit Matrix Product States (MPS) and st

## 星数曲线

```mermaid
xychart-beta
    title "OpenQML-org/OpenQML 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 333
    line [122, 131, 46, 128, 138, 165, 198, 263, 273, 307, 307]
```

2026-12-21 122 → 2027-01-02 307（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1198b46bb99f` · [字段定义](../../DATASET.md)*
