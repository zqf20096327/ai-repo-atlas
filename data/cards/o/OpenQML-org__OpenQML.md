# OpenQML-org/OpenQML

⭐ 165 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/OpenQML-org/OpenQML) · [官网](https://openqml.org) · 组织维护

**面向量子 AI 研究者的量子态建模与混合量子-经典训练 Python 库**

OpenQML 是一个 Python 库，提供原生量子态 AI、量子-经典混合深度学习、量化金融与跨框架量子线路转换功能。核心安装仅依赖 NumPy、SciPy、packaging 与 psutil，重型数值例程使用可选的 C99/OpenMP/SIMD CPU 扩展，Linux GPU 上可用 Triton CUDA 与 NVIDIA cuQuantum。九个子包按首次访问惰性加载。要求 Python 3.10+，采用 Apache 2.0 许可。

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

- 在量子态、CPTP 通道与 POVM 测量上直接构建模型
- 量子层可嵌入 PyTorch/JAX/Flax 模型统一训练
- 线路 IR 可导出至 Qiskit、PennyLane、Cirq、OpenQASM 3、OpenFermion
- 内置多后端模拟路由（态矢量、张量网络、Clifford、稀疏 Pauli）

## 适用场景

- 在自有 CSV/JSONL 数据上训练量子态分类或序列模型
- 在 PyTorch/JAX/Flax 模型中插入参数化量子层
- 跨量子框架转换线路并验证等价性
- 构建投资组合优化与期权定价的量化金融流程

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: OpenQML (Open Quantum Machine Learning) is a Python library for native quantum-state AI, quantum-classical hybrid de
> L37: `openqml.quantumai` builds models directly on quantum states, CPTP channels, and POVM measurements without Transfor

## 星数曲线

```mermaid
xychart-beta
    title "OpenQML-org/OpenQML 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 35 --> 176
    line [122, 131, 46, 128, 138, 165]
```

2026-12-21 122 → 2026-12-27 165（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `95899b1dc811` · [字段定义](../../DATASET.md)*
