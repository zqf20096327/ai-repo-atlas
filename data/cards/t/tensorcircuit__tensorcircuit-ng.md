# tensorcircuit/tensorcircuit-ng

⭐ 100 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tensorcircuit/tensorcircuit-ng) · [官网](https://tensorcircuit-ng.readthedocs.io/en/latest/platform/index.html) · 个人维护 · 中文 README

**AI 原生的量子线路张量网络模拟与实验框架**

基于张量网络引擎的开源量子软件框架，构建于 JAX/TensorFlow/PyTorch 之上，支持自动微分、JIT 编译、向量化并行与多机多 GPU 分布式模拟，覆盖理想、噪声、Clifford、qudit、MPS 近似、模拟演化等线路类型，并可访问真实量子设备。面向量子研究者做变分算法与量子-经典混合范式的大规模模拟；同时面向 AI coding agent 提供 AGENTS.md 规则与 8 个内置 agentic skills（论文复现、性能优化、框架翻译等）。纯 Python 实现，pip 安装。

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

- 张量网络引擎，支持自动微分、JIT、向量化并行与分布式模拟
- 支持 CPU/GPU/QPU 混合部署与真实量子设备访问
- 内置 8 个 agentic skills 与 AGENTS.md 开发规则供 AI 编码代理使用
- 提供 200+ 示例脚本与 40+ 教程笔记本

## 适用场景

- 大规模变分量子算法与量子-经典混合模拟
- 通过 Claude Code/Cursor 等 agent 用自然语言开展量子研究
- 复现已发表论文方法为可运行、可验证的研究工件
- 将 Qiskit/PennyLane 代码翻译为 TC-NG 实现

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L31: TensorCircuit-NG is the next-generation open-source high-performance quantum software framework and an AI-native qu
> L35: TensorCircuit-NG is built on top of modern machine learning frameworks: Jax, TensorFlow, and PyTorch. It is specifi
> L51: TensorCircuit-NG is designed to give AI agents the context, rules, skills, and execution backends required for seri

## 星数曲线

```mermaid
xychart-beta
    title "tensorcircuit/tensorcircuit-ng 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 94 --> 101
    line [95, 96, 97, 98, 97, 99, 100, 100]
```

2026-11-27 95 → 2026-12-26 100（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1ada4d9cfbb7` · [字段定义](../../DATASET.md)*
