# zzhaobh/titaninfra

⭐ 28 · Python · BSD-3-Clause · 推送 2026-12-19 · [GitHub](https://github.com/zzhaobh/titaninfra) · 个人维护 · 中文 README

**大模型全流程训练框架：统一预训练/SFT/CPT/RL**

基于 TorchTitan 分布式运行时的大模型开发框架，围绕弹性数据流组织：覆盖数据准备（JSONL/Parquet→MDS 转换、双层 packing、三种混合模式、DP 感知分片）→ 模型定义 → 分布式执行 → DCP checkpoint 导出 → 监控诊断的完整路径。同一套 ModelConfig、分布式策略与 checkpoint 格式贯穿 Pretrain、SFT、CPT 与 RL 各阶段；RL 模块提供 GRPO、critic-free PPO、actor-critic PPO，使用 vLLM rollout 后端与 NCCL 权重同步，支持断点恢复与多轮环境交互。面向需要从零预训练到后训练的开发者与科研团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 API 与一套运行时贯穿 Pretrain→SFT→CPT→RL 全生命周期
- 弹性数据管线：MDS 转换、双层 packing、proportion/repeat/choose 混合、确定性 resume
- 原生 RL 模块：GRPO/PPO、vLLM rollout、NCCL 权重广播、共置 sleep 模式复用 GPU
- 支持 Qwen3/Qwen2.5/Llama3/DeepSeek V3/V4/GPT-OSS/Gemma4/Kimi-VL 等模型家族配置

## 适用场景

- 从零预训练大模型并沿用同一套代码继续 SFT/CPT/RL
- 在 4 卡等有限 GPU 上做 GRPO/PPO 强化学习训练
- 将 JSONL/Parquet 数据转换为可断点续训的 MDS 分片数据流
- 训练 MoE 模型时监控专家利用率与负载均衡健康度

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: **A full-stack LM development framework built around elastic data streams.**
> L9: We built TitanInfra to make large-model training data easier to compose, scale, and resume. We build on TorchTitan a
> L14: framework—not a thin wrapper around fine-tuning tools. With TorchTitan as the

## 星数曲线

```mermaid
xychart-beta
    title "zzhaobh/titaninfra 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-07 27 → 2026-12-19 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e62e01201d28` · [字段定义](../../DATASET.md)*
