# DaoyuanLi2816/mini-verl

⭐ 317 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/DaoyuanLi2816/mini-verl) · [官网](https://daoyuanli2816.github.io/mini-verl/) · 个人维护 · 中文 README

**单卡运行 verl 风格 PPO/GRPO/OPD 的 LLM 强化学习训练库**

将 verl 风格的 RLHF/RL 工作流带到单张 NVIDIA GPU：单卡按阶段轮流运行 actor、critic、reference、reward、teacher，支持 PPO、GRPO、on-policy distillation 及 SFT、DPO、离线 KD，可复用 verl 配置树与 Hydra overrides，提供断点精确恢复（模型/优化器/数据位置/随机状态）、adapter 与合并权重导出、托管本地 vLLM rollout 加速及多 GPU scale-out 导出。README 给出 T4/L4/RTX 4080/A100 上 0.6B–7B 工作流的实测显存与恢复验证，并注明模型是否放得下取决于 GPU 显存与工作负载。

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

- 单 GPU 分阶段运行 PPO、GRPO、on-policy distillation，另支持 SFT/DPO/离线 KD
- 复用 verl 配置与 Hydra overrides，支持从检查点精确恢复训练
- 托管本地 vLLM rollout（README 实测 2.52x 加速）与分块 log-probs 降低显存
- 提供 export-merged 合并权重导出与 8-GPU verl scale-out 启动包

## 适用场景

- 在消费级显卡或云 T4/L4 实例上本地跑 PPO/GRPO 训练
- 给已有的 verl 实验换到单卡环境继续训练
- 用教师模型反馈对学生模型做 on-policy 蒸馏
- 训练后导出合并权重并迁移到多 GPU 集群

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L16: Run PPO, GRPO and on-policy distillation on one NVIDIA GPU — from consumer RTX
> L70: ## How it works
> L140: miniVERL is an independent Apache-2.0 project for single-GPU NVIDIA CUDA

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/mini-verl 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-19", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 312 --> 318
    line [313, 314, 315, 316, 317, 317]
```

2026-12-04 313 → 2027-01-02 317（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `be7ea3642b23` · [字段定义](../../DATASET.md)*
