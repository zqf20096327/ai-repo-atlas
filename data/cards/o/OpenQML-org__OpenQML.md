# OpenQML-org/OpenQML

⭐ 263 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/OpenQML-org/OpenQML) · [官网](https://openqml.org) · 组织维护

**量子机器学习 Python 库：量子态 AI、混合训练、量化金融与电路转换**

面向量子机器学习研究的 Python 库，包含九个子包：直接在量子态/CPTP 通道/POVM 上建模的 Quantum AI、可嵌入 PyTorch/JAX/Flax 的参数化量子层混合训练、投资组合优化与期权定价的量化金融模块，以及通过共享 IR 在 Qiskit/PennyLane/Cirq/OpenQASM 3 间导出电路的互操作模块。核心仅依赖 NumPy/SciPy/packaging/psutil，子包懒加载，提供 pip 安装、CLI 诊断命令与多后端模拟路由。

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

- 量子态原生 AI：MPS 状态权重、联合寄存器序列读取、四寄存器字符串转换
- 量子层嵌入 PyTorch/JAX/Flax，单一损失下联合训练
- 电路 IR 跨 Qiskit/PennyLane/Cirq/OpenQASM 3 导出与等价性验证
- 多引擎模拟路由（statevector/张量网络/Clifford/稀疏 Pauli）

## 适用场景

- 在自己的 CSV/JSONL 数据上训练量子态分类或序列模型
- 在现有 PyTorch/JAX 模型中嵌入参数化量子层
- 投资组合优化、风险估计与波动率期权定价
- 将电路在不同量子框架间转换并检查目标 SDK 支持

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: OpenQML (Open Quantum Machine Learning) is a Python library for native quantum-state AI, quantum-classical hybrid de
> L37: `openqml.quantumai` builds models directly on quantum states, CPTP channels, and POVM measurements without Transfor
> L55: `NativeQuantumStateAI` encodes text or numeric vectors into normalized `n`-qubit Matrix Product States (MPS) and st

## 星数曲线

```mermaid
xychart-beta
    title "OpenQML-org/OpenQML 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 25 --> 284
    line [122, 131, 46, 128, 138, 165, 198, 263]
```

2026-12-21 122 → 2026-12-30 263（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5c241e964b11` · [字段定义](../../DATASET.md)*
