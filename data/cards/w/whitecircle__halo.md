# whitecircle/halo

⭐ 2,762 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/whitecircle/halo) · [官网](https://whitecircle.com/halo) · 组织维护

**面向开发者的大语言与多模态模型分布式训练框架**

White Circle 开发的开源训练框架，支持预训练、SFT、偏好优化、全异步多轮 RL（GRPO）等方法。直接训练 Hugging Face 模型，checkpoint 保持标准 SafeTensors。单一代码库可在单 GPU 到多节点运行，提供 EP/CP/TP/ETT/PP 并行、FSDP2、BF16 训练。RL 部分训练与 rollout 分进程，多轮环境 rollout 以 Ray actor 对接 vLLM 或 SGLang 服务，经 NCCL 推送权重。通过 whitehalo PyPI 启动器配合 Docker/Podman 镜像运行，宿主机无需 torch 环境。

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

- 支持预训练、SFT、偏好优化、蒸馏与全异步多轮 RL，共享同一并行与 checkpoint 基础设施
- EP/CP/TP/ETP/PP 五轴可独立配置组合的并行，基于 PyTorch FSDP2/DTensor/DeviceMesh 与 DeepEP
- 直接训练 Hugging Face 模型，checkpoint 兼容 from_pretrained 与标准 SafeTensors
- 训练镜像内置面向 Claude Code 和 Codex 的 agent skills 及 agent-docs 技术参考

## 适用场景

- 对开源 LLM 或 VLM 做单机 LoRA 微调或多节点全量预训练
- 跑全异步 GRPO：环境 rollout 对接 vLLM/SGLang 服务并按环境评分奖励
- 在 B200/B300 或 H100/H200 上训练 MoE 模型并用 Expert Parallelism 切分
- 用 coding agent 按内置 skills 启动训练任务、调并行配置、调试分布式运行

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L16: Halo is an open-source framework built by White Circle for training large language and multimodal models. It suppor
> L59: - RL is asynchronous, with training and rollout serving in separate processes. Multi-turn environment rollouts run 
> L148: - `whitehalo` (`pip install whitehalo`, CLI + Python SDK) runs on your host, which needs no `torch` or CUDA instal

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/halo 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 680 --> 2951
    line [869, 1151, 1198, 1250, 1288, 1321, 1631, 2182, 2361, 2409, 2430, 2437, 2479, 2559, 2618, 2692, 2699, 2708, 2733, 2739, 2743, 2749, 2752, 2755, 2760, 2761, 2762]
```

2026-11-25 869 → 2026-12-24 2,762（+1,893）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `55f0d8d49bca` · [字段定义](../../DATASET.md)*
