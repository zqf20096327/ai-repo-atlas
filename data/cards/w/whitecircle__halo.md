# whitecircle/halo

⭐ 2,361 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/whitecircle/halo) · [官网](https://whitecircle.com/halo) · 组织维护

**供开发者训练大语言与多模态模型的开源框架**

White Circle 开发的开源训练框架，覆盖预训练、SFT、偏好优化与全异步多轮强化学习（GRPO）。同一代码库可在单 GPU 或多节点运行，支持 EP/CP/TP/ETT/PP 并行、FSDP2、BF16 训练与分布式 rollout。直接训练 Hugging Face 模型，checkpoint 保持 SafeTensors 格式并可用 from_pretrained 加载。RL 侧训练与 rollout 服务分进程运行，多轮环境 rollout 以 Ray actor 对接 vLLM 或 SGLang 服务器。安装依赖 Docker 镜像（Blackwell/Hopper 架构分版），主机可通过 PyPI 启动器 whitehalo 免本地 CUDA 环境运行。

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

- 支持预训练、SFT、偏好优化与全异步多轮 RL，共享同一并行与 checkpoint 基础设施
- 单 GPU 到多节点同一代码库，EP/CP/TP/ETT/PP 五轴并行独立配置并可组合
- RL rollout 以 Ray actor 对接 vLLM/SGLang 服务器，经 NCCL 推送权重
- 镜像内置 agent skills，文档分 human-docs 与 agent-docs 两套

## 适用场景

- 对自有或开源 LLM/MoE 模型做 SFT、LoRA 微调与偏好优化
- 搭建多轮环境下的异步 GRPO 强化学习训练流程
- 在多节点 GPU 集群上做大规模并行训练
- 用 vLLM/SGLang 服务器承载 rollout 并训练 agent 策略

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L16: Halo is an open-source framework built by White Circle for training large language and multimodal models. It suppor
> L18: The same codebase runs on one GPU or across multiple nodes, with expert, context, tensor, expert-tensor and pipelin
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8dd708a259c2` · [字段定义](../../DATASET.md)*
