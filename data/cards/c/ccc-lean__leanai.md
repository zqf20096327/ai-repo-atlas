# ccc-lean/leanai

⭐ 9 · Lean · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ccc-lean/leanai) · 组织维护 · 中文 README

**为 Lean 4 提供涵盖 ML/神经网络/LLM 推理等的一体化通用工具包**

以单一 Lake monorepo 形式组织的 Lean 4 工具包集合，将 Lean 从定理证明推向通用计算：提供 NumPy 式张量与自动微分、scikit-learn 式机器学习、PyTorch 风格神经网络、gym 式强化学习环境、Llama 架构的 LLM 推理引擎（可运行 SmolLM2-135M）、PPO 训练、专家系统，以及数据库、Web 框架、GUI、绘图、办公文件等模块。绝大多数代码为纯 Lean 实现，仅数据库、TLS 与张量加速后端通过 FFI 使用少量 Rust 原生组件。需要 elan 与 Lean 4.36.0，仓库根目录 `lake build` 即可构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NumPy/PyTorch/scikit-learn 式的 ML 与神经网络模块（tape autodiff、Adam/AdamW、MNIST）
- 纯 Lean 的 LLM 推理引擎：safetensors 加载、HF BPE 分词、Llama 架构前向，可运行 SmolLM2-135M 并多轮对话
- gym 式 RL 环境（FrozenLake/CartPole）与 PPO 训练、五子棋 AlphaZero 式对弈
- Cranelift JIT 与 Apple MPS GPU matmul 加速后端（`ir/`），并含 Claude Code 风格编码 agent

## 适用场景

- 在 Lean 4 项目中做张量计算、统计与机器学习
- 在纯 Lean 环境下本地运行 Llama 架构小模型推理
- 用 PPO 训练强化学习环境或体验 AlphaZero 式五子棋
- 把 Lean 用作数据库、Web 服务、CLI、绘图等日常计算工具链

## 场景标签

`编码 Agent` `推理引擎` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L11: Lean is famous for theorem proving and formalized mathematics. But its strict, statically-typed, total language is 
> L15: - **AI** = *Artificial Intelligence* — neural networks, machine learning, RL environments, and an LLM coding agent,
> L44: Everything is implemented in Lean itself, end to end and reproducible (seeded RNG everywhere). Only a few small, cl

## 星数曲线

```mermaid
xychart-beta
    title "ccc-lean/leanai 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 10
    line [8, 9, 9]
```

2026-12-13 8 → 2026-12-31 9（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `aff0a2ec84aa` · [字段定义](../../DATASET.md)*
