# bytedance/Invariant-kernel

⭐ 60 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bytedance/Invariant-kernel) · 组织维护 · 中文 README

**为 LLM 强化学习提供训练与推理逐位一致内核的库**

针对 on-policy RL（GRPO/DAPO）中 rollout 与训练框架因浮点求和顺序不同导致的 log-prob 不一致（TIM）问题，以固定归约顺序重写推理（prefill/decode）与训练（前向/反向）两套算子栈，覆盖 attention、MoE、FP8 GEMM、paged cache 等，提供 vLLM 插件、Transformers 适配器、VeOmni/VeRL 集成，官方 checkpoint 无需改动即可使用。以 Python 包形式分发，依赖 SM100（B200）GPU 与固定的 Python 3.12 版本锁定环境。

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

- 固定归约顺序实现 rollout prefill==decode==train 逐位一致（max diff == 0）
- 通过 vLLM general_plugins 插件与 runtime adapter 层接入，无需 fork 框架
- rollout log-prob 可直接复用，免去每步重算 old_log_prob
- 提供 3-arm A/B RL 配方与逐步精确性自动检查

## 适用场景

- 排查 RL 训练中奖励中途坍缩或 eval 静默下降的问题
- 在 vLLM 服务中获得与 batch 大小无关的确定性输出
- 复用 rollout log-prob 以缩短 RL 每步耗时
- 在自建 PyTorch/Megatron/SGLang 模型中调用一致的 ops/nn 内核

## 场景标签

`推理引擎` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **Fast and Bitwise-Consistent Kernels for LLM Reinforcement Learning, Training, and Inference** — *CuTe, CUDA, and T
> L65: Invariant Kernel delivers its rewritten training and inference kernels through a **plugin and runtime adapter layer
> L88: ## Installation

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0c0b228c2232` · [字段定义](../../DATASET.md)*
