# tensorcircuit/tensorcircuit-ng

⭐ 97 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/tensorcircuit/tensorcircuit-ng) · [官网](https://tensorcircuit-ng.readthedocs.io/en/latest/platform/index.html) · 组织维护 · 中文 README

**AI 原生量子软件框架：把量子研究问题变成可执行实验**

基于张量网络引擎的量子软件框架，支持自动微分、JIT 编译、向量化并行、GPU 加速与分布式训练，可组合量子电路、神经网络与张量网络。构建于 Jax、TensorFlow、PyTorch 之上，覆盖理想、噪声、Clifford、qudit、近似、模拟等模拟场景，并提供真实量子硬件访问。内含 AGENTS.md 规则与 8 个 agentic skills（论文复现、性能优化、框架翻译等），面向使用 AI 编码代理做量子研究的科研人员。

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

- 张量网络引擎，支持 1000+ qubit 一维 VQE 工作流
- 基于 Jax/TensorFlow/PyTorch，支持 AD、JIT、多 GPU 多主机分布式模拟
- 内置 8 个 agentic skills 与 AGENTS.md 代理开发规则
- 支持多种电路类型（噪声/Clifford/qudit/MPS/模拟/对称/费米子）

## 适用场景

- 变分量子算法（VQE/QAOA/QML）的大规模经典模拟
- 配合 Claude Code/Cursor 等 AI 代理撰写与优化量子实验脚本
- 通过真实量子设备与 CPU/GPU/QPU 混合部署执行实验
- 将 Qiskit/PennyLane 代码端到端翻译为 TC-NG

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L31: TensorCircuit-NG is the next-generation open-source high-performance quantum software framework and an AI-native qu
> L35: TensorCircuit-NG is built on top of modern machine learning frameworks: Jax, TensorFlow, and PyTorch. It is specifi
> L49: ### Agentic Quantum Research (Recommended)

## 星数曲线

```mermaid
xychart-beta
    title "tensorcircuit/tensorcircuit-ng 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 94 --> 99
    line [95, 96, 97, 98, 97, 97]
```

2026-11-15 95 → 2026-12-14 97（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ee8945de3964` · [字段定义](../../DATASET.md)*
