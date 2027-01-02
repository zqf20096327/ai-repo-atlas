# bytedance/Invariant-kernel

⭐ 60 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bytedance/Invariant-kernel) · 组织维护

**为 LLM 强化学习提供 rollout 与训练位数级一致的内核库**

面向 GRPO/DAPO 等 on-policy 强化学习场景，解决推理引擎与训练框架间浮点求和顺序不一致导致的 train-inference mismatch（TIM）。机制是以固定归约顺序重写推理（CuTe/CUDA/Triton 内核：attention、MoE、FP8 GEMM、paged cache 等）与训练（前向/反向、FSDP2、专家并行）两侧算子栈，使 rollout 与训练 log-prob 逐位一致（max diff == 0），从而直接复用 rollout log-prob。通过 vLLM plugin 与 Transformers/VeOmni/VeRL 适配器接入，锁定版本为 vLLM 0.35.0、VeRL 0.10.0、PyTorch 2.14.0 等；运行环境限定 SM100（B200）GPU 与 Python 3.12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定归约顺序实现 prefill/decode/train 逐位一致（max diff == 0，IS ratio == 1.0）
- 通过 vLLM general_plugins 与适配器层 drop-in 接入，官方 checkpoint 无需修改
- 提供 vLLM 服务、SFT、VeRL 三臂 RL 四条使用路径与 0-ULP 校验示例
- 支持 BF16 与可选 FP8/MXFP8 W8A8，覆盖 26B 至 749B 模型

## 适用场景

- 大规模 on-policy RL（GRPO/DAPO）中消除 rollout 与训练的 log-prob 偏差
- 复用 rollout log-prob 以省去训练端每步重算 old_log_prob
- 需要 batch-invariant 的确定性 vLLM 推理服务
- 在 VeOmni 上做多 GPU FSDP2/专家并行 SFT

## 场景标签

`强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: On-policy RL algorithms like **GRPO** and **DAPO** assume that the inference engine (rollout) and the training fram
> L17: **Invariant Kernel removes the mismatch by rewriting both stacks from the ground up.** Instead of patching one side
> L69: |**vLLM**|`vLLM (0.35.0)`|Standard `vllm.general_plugins` plugin + 1 small compatibility patch (`patches/vllm/`)|Co

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/Invariant-kernel 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 63
    line [28, 36, 41, 42, 44, 50, 51, 52, 55, 60, 60]
```

2026-12-18 28 → 2027-01-02 60（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `039b4f65a697` · [字段定义](../../DATASET.md)*
