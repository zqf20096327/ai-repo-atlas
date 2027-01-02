# OpenQML-org/OpenQML

⭐ 341 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/OpenQML-org/OpenQML) · [官网](https://openqml.org) · 组织维护

**面向量子 AI 研究者的量子-经典混合模型训练 Python 库**

OpenQML 是用于原生量子态 AI、量子-经典混合深度学习、量化金融与跨框架量子线路转换的 Python 库。核心依赖仅 NumPy、SciPy、packaging、psutil，子包按需懒加载；提供 MPS 量子态权重训练、量子线路模拟路由、参数化量子层嵌入 PyTorch/JAX/Flax、组合优化与期权定价等模块，并支持向 Qiskit、PennyLane、Cirq、OpenQASM 3 导出线路。目前实验主要在模拟量子态空间进行。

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

- 原生量子态 AI：文本直接编码为量子态，权重以 MPS 矩阵乘积态存储
- 量子层可直接嵌入 PyTorch/JAX/Flax 模型统一训练
- 跨框架线路 IR：导出到 Qiskit、PennyLane、Cirq、OpenQASM 3、OpenFermion
- 多引擎模拟路由（statevector/密度矩阵/张量网络/Clifford 等）

## 适用场景

- 研究量子态表示的学习与推理
- 在现有 PyTorch/JAX 模型中加入参数化量子层
- 量化金融中的组合优化与期权定价实验
- 在 Qiskit/PennyLane/Cirq 之间转换量子线路

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: OpenQML (Open Quantum Machine Learning) is a Python library for native quantum-state AI, quantum-classical hybrid de
> L36: We pioneered a research and development approach to native quantum AI in which text is encoded directly into quantu
> L66: `NativeQuantumStateAI` encodes text or numeric vectors into normalized `n`-qubit Matrix Product States (MPS) and st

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `047bfd303eeb` · [字段定义](../../DATASET.md)*
