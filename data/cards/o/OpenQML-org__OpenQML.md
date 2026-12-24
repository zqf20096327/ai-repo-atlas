# OpenQML-org/OpenQML

⭐ 128 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OpenQML-org/OpenQML) · [官网](https://openqml.org) · 组织维护

**量子态 AI 与量子-经典混合模型训练的 Python 库**

面向量子 AI 研究的 Python 库，包含九个子包：quantumai 在量子态/MPS 上直接构建分类、序列与字符串转换模型；qml/autodiff 提供可嵌入 PyTorch/JAX/Flax 的参数化量子层与梯度、流形几何工具；finance 提供组合优化、风险估计与量子幅度估计；ir/interop 支持电路在 Qiskit、PennyLane、Cirq、OpenQASM 3 间的导出与等价性验证。核心依赖仅 NumPy/SciPy/packaging/psutil，CPU 扩展与 CUDA 后端可选，子包惰性加载，提供 CLI（doctor/info/quickstart）。README 声明其面向模拟量子态空间而非通用语言建模。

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

- quantumai 子包在 MPS 量子态上直接训练分类与序列模型，Born-rule 读出
- 量子层可嵌入 PyTorch/JAX/Flax，与经典权重在同一损失下训练
- 电路 IR 支持导出 Qiskit/PennyLane/Cirq/OpenQASM 3，含等价性验证
- 多后端仿真路由（statevector/张量网络/Clifford/稀疏 Pauli），内存预算检查

## 适用场景

- 在自定义 CSV/JSONL 数据上训练量子态分类或序列模型
- 把参数化量子层加入现有 PyTorch/JAX 模型做混合训练
- 将一份符号电路导出到多个量子框架并检查兼容性
- 做组合优化与期权定价的量化金融研究

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L6: OpenQML is a Python library for native quantum-state AI, quantum-classical hybrid deep learning, quantitative financ
> L35: `openqml.quantumai` builds models directly on quantum states, CPTP channels, and POVM measurements without Transfor
> L90: This subpackage targets simulated quantum state spaces rather than general-purpose language modeling.

## 星数曲线

```mermaid
xychart-beta
    title "OpenQML-org/OpenQML 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 139
    line [122, 131, 46]
```

2026-12-21 122 → 2026-12-24 46（-76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `874c7ec2fb19` · [字段定义](../../DATASET.md)*
