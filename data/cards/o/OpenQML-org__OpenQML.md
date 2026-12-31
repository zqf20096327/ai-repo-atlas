# OpenQML-org/OpenQML

⭐ 273 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OpenQML-org/OpenQML) · [官网](https://openqml.org) · 组织维护

**给研究者的量子机器学习 Python 库：量子 AI、混合训练、金融与电路转换**

面向量子机器学习与量化金融研究者的 Python 库，提供四个方向的功能：将文本编码为量子态并以 MPS 作为权重的原生量子 AI 训练；可嵌入 PyTorch/JAX/Flax 模型的参数化量子层；组合优化、幅度估计等量化金融模块；以及可导出到 Qiskit/PennyLane/Cirq/OpenQASM 3 的共享电路 IR 与跨框架互操作。核心安装仅依赖 NumPy、SciPy、packaging、psutil，重型数值例程通过可选的 C99/OpenMP/SIMD CPU 扩展和 Linux GPU 上的 Triton CUDA/cuQuantum 加速，子包按需懒加载。实验以模拟量子态空间为主。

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

- 原生量子态 AI：文本编码为量子态，MPS 权重训练与 Born-rule 读出
- 参数化量子层可嵌入 PyTorch/JAX/Flax 并统一训练
- 电路 IR 支持 Qiskit/PennyLane/Cirq/OpenQASM 3 导出与等价性验证
- 金融模块含组合优化、迭代量子幅度估计与粗糙波动率期权定价

## 适用场景

- 在模拟量子态空间中做量子机器学习实验
- 在现有 PyTorch/JAX 模型中加入可训练的量子层
- 做量化金融的组合优化与期权定价研究
- 将同一电路定义转换导出到不同量子框架

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: OpenQML (Open Quantum Machine Learning) is a Python library for native quantum-state AI, quantum-classical hybrid de
> L35: ### Quantum AI (`openqml.quantumai`)
> L37: We pioneered a research and development approach to native quantum AI in which text is encoded directly into quantu

## 星数曲线

```mermaid
xychart-beta
    title "OpenQML-org/OpenQML 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 24 --> 295
    line [122, 131, 46, 128, 138, 165, 198, 263, 273]
```

2026-12-21 122 → 2026-12-31 273（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `74179a33233d` · [字段定义](../../DATASET.md)*
