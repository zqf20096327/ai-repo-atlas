# mii-llm/palingenesis

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/mii-llm/palingenesis) · [官网](https://mii-llm.github.io/palingenesis/) · 组织维护

**单配置训练 LLM 与 agent 的后训练框架（SFT/RL/蒸馏/DPO）**

以统一配置文件驱动 LLM 后训练全流程：SFT（含工具调用轨迹）、Agentic RL（GRPO/CISPO，在 vLLM/SGLang 上做 token 级 RLVR）、on-policy/off-policy 蒸馏、DPO 系列偏好优化、QAT、LoRA、继续预训练与模型合并。通过 `pgs` CLI 完成初始化、训练、数据准备、评测与断点续训；内置 14 个已审计环境，覆盖 12 种模拟 agent harness；支持 FSDP 多卡、SLURM 多节点与 Kubernetes 容器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 `pgs` CLI 覆盖 SFT、RL、蒸馏、DPO、QAT、LoRA、合并、评测全流程
- Agentic RL：token 级 RLVR，14 个内置环境，12 种 agent harness 模拟
- 显存优化：分块损失、选择性激活检查点、8-bit 优化器，Qwen3.5-4B 微调约 16 GiB 可跑
- 支持 AMD ROCm、多节点 SLURM 与 Kubernetes 容器扩展

## 适用场景

- 用一份 YAML 配置微调自己的 LLM（SFT/DPO/蒸馏）
- 对工具调用型 agent 做 GRPO 强化学习训练
- 单卡 16 GiB 显存内做小模型后训练
- SLURM 集群或 Kubernetes 上扩展多节点训练

## 场景标签

`微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Post-train LLMs from one config: SFT, Agentic RL, on-policy distillation, DPO/ProD, QAT, and merging.**
> L56: |**Agentic RL**: token-exact RLVR with GRPO / CISPO, AEM, DUET adaptive rollout budgeting, ECHO observation loss, a

## 星数曲线

```mermaid
xychart-beta
    title "mii-llm/palingenesis 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 18, 19, 19]
```

2026-12-14 13 → 2026-12-24 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6c252acc931f` · [字段定义](../../DATASET.md)*
