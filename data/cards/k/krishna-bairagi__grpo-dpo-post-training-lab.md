# krishna-bairagi/grpo-dpo-post-training-lab

⭐ 18 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/krishna-bairagi/grpo-dpo-post-training-lab) · 个人维护

**从零实现 GRPO/DPO/SimPO 的 LLM 后训练实验库**

基于 PyTorch 从零实现三种 LLM 后训练目标：GRPO（RLVR）、DPO 与 SimPO，并附带确定性程序化验证器、无偏 pass@k 评估和 RoPE 架构的 TinyCausalLM 以支持 CPU/MPS 上的实验。提供 uvx 一键运行 CPU 演示与 pip 安装，另含 Hugging Face TRL 的多 GPU YAML 配方（8x A100/H100，配合 DeepSpeed、vLLM）供 Qwen2.5-7B 扩展训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现 GRPO(DAPO 非对称裁剪)、DPO/cDPO、SimPO 三种后训练目标
- 程序化 RLVR 验证器（数学格式/JSON Schema/工具调用/加权组合，含反 reward-hacking 机制）
- TinyCausalLM 支持 CPU/MPS 本地实验，附 CPU 基准输出
- TRL 多 GPU YAML 配方支持 8x A100/H100 集群

## 适用场景

- 在 CPU 上跑通 GRPO/DPO/SimPO 训练流程做算法学习
- 为数学推理任务构建程序化奖励验证器
- 在多 GPU 集群上对 Qwen2.5-7B 执行后训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: A clean, production-grade PyTorch implementation of modern LLM post-training objectives — **GRPO (Group Relative Pol
> L52: Eliminates the value critic by sampling $G$ on-policy rollouts $\{y_1, \dots, y_G\}$ per prompt, scoring each with 
> L96: ## Scaling to Multi-GPU Clusters with Hugging Face TRL

## 星数曲线

```mermaid
xychart-beta
    title "krishna-bairagi/grpo-dpo-post-training-lab 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [18, 19, 18, 18]
```

2026-12-21 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `146507eb5a27` · [字段定义](../../DATASET.md)*
