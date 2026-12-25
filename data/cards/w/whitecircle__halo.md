# whitecircle/halo

⭐ 2,764 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/whitecircle/halo) · [官网](https://whitecircle.com/halo) · 组织维护

**面向开发者的 LLM/多模态分布式训练框架**

White Circle 开发的开源训练框架，覆盖预训练、SFT、偏好优化、蒸馏、奖励/分类/嵌入模型与异步多轮 RL。基于 PyTorch 分布式栈（FSDP2、DTensor、DeviceMesh、DeepEP），直接训练 Hugging Face 模型，检查点保持标准 SafeTensors；单卡与多节点使用同一代码库，支持 EP/CP/TP/ETT/PP 并行组合。运行路径为 Docker 镜像（Blackwell/Hopper 两种架构镜像）加 PyPI 上的 whitehalo 启动器，主机无需安装 torch 或 CUDA。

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

- 同一代码库支持单 GPU 到多节点，提供 EP/CP/TP/ETT/PP 五种并行
- RL 异步化：训练与 rollout 分进程，多轮环境 rollout 以 Ray actor 对接 vLLM/SGLang
- 直接训练 Hugging Face 模型，检查点仍可用 from_pretrained 加载
- 镜像内附带 Claude Code/Codex 可发现的 agent skills，文档分 human-docs 与 agent-docs 两套

## 适用场景

- 对 Qwen/DeepSeek 等 MoE 模型做 SFT、LoRA 或 GRPO 训练
- 搭建带多轮环境交互的异步 RL 训练流水线
- 在多节点集群上用统一配置切换并行策略
- 为编码 agent 提供训练任务的技能与完整技术参考文档

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: Halo is an open-source framework built by White Circle for training large language and multimodal models. It suppor
> L47: - RL is asynchronous, with training and rollout serving in separate processes. Multi-turn environment rollouts run 
> L82: Halo ships as separate Docker images for Blackwell and Hopper, with PyTorch, Flash Attention, and

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/halo 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 990 --> 2925
    line [1151, 1198, 1250, 1288, 1321, 1631, 2182, 2361, 2409, 2430, 2437, 2479, 2559, 2618, 2692, 2699, 2708, 2733, 2739, 2743, 2749, 2752, 2755, 2760, 2761, 2762, 2764]
```

2026-11-26 1,151 → 2026-12-25 2,764（+1,613）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8c8fa2f53e1f` · [字段定义](../../DATASET.md)*
