# metal-rl/MetalRL

⭐ 26 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/metal-rl/MetalRL) · 组织维护 · 中文 README

**在 Apple Silicon 上做全参数 RLVR 后训练的框架**

基于 MLX 与自研 Metal kernel 的 RLVR 训练框架，面向 Apple Silicon 统一内存架构：Rollout 与 Learner 共享零拷贝权重，提供 BF16/FP16 随机舍入与 8-bit 块量化 kernel、分块 LM-head 反向与梯度检查点、冻结嵌入表 mmap offload；训练算法内置 GRPO/Dr.GRPO/DAPO 与截断重要性采样，附带 Countdown、Math、SVG 验证器与 JSONL 指标记录。支持单台 Mac 运行，多机 Thunderbolt RDMA（JACCL）标注为后续提供。要求 macOS、Python 3.11–3.13 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rollout/Learner 零拷贝共享统一内存权重
- 自研 Metal kernel：随机舍入与 8-bit 块量化优化器
- 内置 GRPO/Dr.GRPO/DAPO 与 TIS 的 RLVR 训练循环
- safetensors 断点保存/恢复与 JSONL 可观测指标

## 适用场景

- 在 Mac 上对 MoE 模型做全参数 RLVR 后训练
- 用 Countdown/Math/SVG 验证器训练推理类任务
- 在多台 Mac 上扩展分布式训练

## 场景标签

`强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: **MetalRL** is an open-source **RLVR (Reinforcement Learning with Verifiable Rewards)** training framework designed
> L50: Requires macOS on Apple Silicon, Python 3.11–3.13, and uv.

## 星数曲线

```mermaid
xychart-beta
    title "metal-rl/MetalRL 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 27
    line [13, 20, 22, 24, 25, 26, 26]
```

2026-12-06 13 → 2027-01-02 26（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b6f4237580f8` · [字段定义](../../DATASET.md)*
