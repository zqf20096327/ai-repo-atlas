# DaoyuanLi2816/mini-verl

⭐ 316 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/DaoyuanLi2816/mini-verl) · [官网](https://daoyuanli2816.github.io/mini-verl/) · 个人维护 · 中文 README

**单 GPU 运行 verl 风格 PPO/GRPO/蒸馏训练的库**

将 verl 风格的强化学习训练移植到单块 NVIDIA GPU 上：支持 PPO、GRPO 与 on-policy distillation，可在消费级 RTX 与数据中心 A100/H100 上运行；按阶段在同一 GPU 上串行调度 actor、critic、reference、reward 与 teacher 角色，支持恢复中断训练、导出 adapter 与合并权重，并提供 verl 配置树/Hydra override 的绑定方式。通过 PyPI 发布，CUDA 版 PyTorch 需单独安装。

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

- 单 GPU 分阶段运行 PPO/GRPO/on-policy 蒸馏
- 复用 verl 配置与 Hydra overrides，支持从 checkpoint 精确恢复
- 可选 vLLM RL rollout 与分块 log-prob 以降低 VRAM 占用
- 导出 adapter、数据集与 FP32 校验的合并 HF 权重，并提供多 GPU verl scale-out 打包

## 适用场景

- 在没有多 GPU 集群时本地跑 LLM 强化学习训练实验
- 将已有 verl 实验配置迁移到单卡环境运行
- 在消费级 GPU 上做小模型的知识蒸馏
- 训练完成后导出权重再迁移到多 GPU/集群环境

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L1: miniVERL — verl for a single GPU
> L14: **verl for a single GPU.**
> L126: miniVERL is an independent Apache-2.0 project for single-GPU NVIDIA CUDA

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/mini-verl 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-25"]
    y-axis "stars" 312 --> 317
    line [313, 314, 315, 316, 316]
```

2026-11-26 313 → 2026-12-25 316（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `93eeff294a1f` · [字段定义](../../DATASET.md)*
