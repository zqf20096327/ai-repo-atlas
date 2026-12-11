# whitecircle/halo

⭐ 2,559 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/whitecircle/halo) · [官网](https://whitecircle.com/halo) · 组织维护

**给开发者训练大语言与多模态模型的分布式框架**

White Circle 开发的开源训练框架，覆盖预训练、SFT、偏好优化与全异步多轮强化学习（GRPO）。训练代码直接作用于 Hugging Face 模型，检查点保持标准 SafeTensors；同一代码可在单 GPU 到多节点运行，提供 EP/CP/TP/ETT/PP 并行与 FSDP2。RL 侧训练与 rollout 分进程，经 Ray actor 对接 vLLM 或 SGLang 推理服务器，通过 NCCL 推送权重。提供 PyPI 启动器 whitehalo 与面向 Blackwell/Hopper 的 Docker 镜像，另附供编码 agent 使用的 agent-docs 与技能包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持预训练、SFT、偏好优化与全异步多轮 RL（GRPO）
- 单 GPU 到多节点同一代码库，支持 EP/CP/TP/ETT/PP 并行与 FSDP2
- 异步 RL 以 Ray actor 对接 vLLM/SGLang rollout 服务器并经 NCCL 推送权重
- 提供 whitehalo PyPI 启动器与 Blackwell/Hopper 专用 Docker 镜像

## 适用场景

- 对 Qwen 等 Hugging Face 模型做 LoRA 或全参微调
- 在多节点集群上运行分布式预训练
- 搭建带多轮环境交互的异步 GRPO 强化学习训练
- 用编码 agent 辅助配置并行策略与调试分布式训练

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L16: Halo is an open-source framework built by White Circle for training large language and multimodal models. It suppor
> L18: The same codebase runs on one GPU or across multiple nodes, with expert, context, tensor, expert-tensor and pipelin
> L59: - RL is asynchronous, with training and rollout serving in separate processes. Multi-turn environment rollouts run 

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/halo 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 687 --> 2729
    line [857, 860, 861, 862, 863, 864, 867, 868, 869, 1151, 1198, 1250, 1288, 1321, 1631, 2182, 2361, 2409, 2430, 2437, 2479, 2559, 2559]
```

2026-11-12 857 → 2026-12-11 2,559（+1,702）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fa939ab8b432` · [字段定义](../../DATASET.md)*
