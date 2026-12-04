# whitecircle/halo

⭐ 2,361 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/whitecircle/halo) · [官网](https://whitecircle.com/halo) · 组织维护

**面向开发者的 LLM 与多模态模型训练框架**

Halo 是 White Circle 开发的开源训练框架，支持预训练、SFT、偏好优化与全异步多轮强化学习（GRPO）。同一代码库可在单 GPU 到多节点运行，提供 EP/CP/TP/ETT/PP 并行、FSDP2 与 BF16 训练。直接训练 Hugging Face 模型，checkpoint 保持标准 SafeTensors 格式。异步 RL 中训练与 rollout 分进程运行，多轮环境 rollout 以 Ray actor 对接 vLLM 或 SGLang 服务器。以 PyPI 启动器（whitehalo）加架构专用 Docker 镜像分发，容器内含训练所需依赖。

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

- 支持预训练、SFT、偏好优化、蒸馏与全异步多轮 RL
- EP/CP/TP/ETT/PP 并行与 FSDP2，单 GPU 到多节点同一代码库
- 直接训练 Hugging Face 模型，checkpoint 保持 SafeTensors
- 训练镜像内置面向 Claude Code 与 Codex 的 agent 技能

## 适用场景

- 对 LLM 或多模态模型做 SFT 与 LoRA 微调
- 运行带环境 rollout 的异步 GRPO 强化学习训练
- 在多节点上做 MoE 模型的并行训练
- 合并 EP 分片、量化 checkpoint 等训练周边任务

## 场景标签

`模型训练` `微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L16: Halo is an open-source framework built by White Circle for training large language and multimodal models. It suppor
> L59: - RL is asynchronous, with training and rollout serving in separate processes. Multi-turn environment rollouts run 

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/halo 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 682 --> 2513
    line [839, 834, 851, 855, 857, 860, 861, 862, 863, 864, 867, 868, 869, 1151, 1198, 1250, 1288, 1321, 1631, 2182, 2361]
```

2026-11-01 839 → 2026-12-04 2,361（+1,522）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `fab2e48008e1` · [字段定义](../../DATASET.md)*
