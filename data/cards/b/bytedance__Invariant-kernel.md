# bytedance/Invariant-kernel

⭐ 60 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bytedance/Invariant-kernel) · 组织维护

**面向 LLM 强化学习的位一致 GPU 算子库：消除 rollout 与训练数值不一致**

用 CuTe/CUDA/Triton 从零重写推理与训练两侧算子栈（attention、MoE、FP8 GEMM、paged cache、TP/EP 集合通信等），统一归约顺序，使 rollout prefill/decode 与训练前向的 token log-prob 逐位一致（max diff == 0），从而省去重要性采样修正与 old log-prob 重算。通过插件与运行时适配层接入 vLLM、Transformers、VeOmni、VeRL，支持 GRPO/DAPO 等在策略 RL。MIT 许可，目标 B200/SM100 硬件，Python 3.12 环境由 uv.lock 锁定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一固定归约顺序，实现 prefill == decode == train 的逐位一致（max diff == 0）
- 以 vLLM general_plugins 插件与 VeRL/VeOmni 适配器形式 drop-in 接入，无需 fork 框架
- 支持 FP8 W8A8 与 CUDA Graph replay，提供 invariant-vllm serve 启动命令
- 提供三臂 A/B 验证套件与逐 step 一致性检查

## 适用场景

- 跑 GRPO/DAPO 强化学习时消除 train-inference mismatch 导致的训练崩塌
- 需要直接复用 rollout log-prob 以省去重算开销的训练流程
- 需要 batch size 无关的确定性（batch-invariant）vLLM 推理服务

## 场景标签

`强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # Invariant Kernel
> L61: Invariant Kernel delivers its rewritten training and inference kernels through a **plugin and runtime adapter layer
> L82: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/Invariant-kernel 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 63
    line [28, 36, 41, 42, 44, 50, 51, 52, 55, 60, 60]
```

2026-12-18 28 → 2027-01-01 60（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb5ac67d6c85` · [字段定义](../../DATASET.md)*
