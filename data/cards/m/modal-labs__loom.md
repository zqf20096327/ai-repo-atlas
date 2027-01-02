# modal-labs/loom

⭐ 16 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/modal-labs/loom) · 组织维护

**面向 Spindle 的多 LoRA 分布式 LLM 训练库**

由 Modal Labs 维护的 LLM 训练库，围绕多 LoRA 微调设计：每个 adapter 可按独立调度更新，支持 FSDP、EP（MoonEP 风格）与 CP（AllGather-KV）三种并行方式，训练全程保持位级确定性与批不变性（KL0）。提供全量微调（lora_rank=0）、视觉语言模型训练、自定义损失、异步 adapter 检查点保存、MoE CUDA graph 重放，并内置基准脚本与 Perfetto trace 输出。README 说明全量微调支持不如多 LoRA 成熟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 LoRA 训练：每个 adapter 独立调度，融合 CUDA-graph 内核
- 仅支持 FSDP/EP/CP 三种并行，位级确定性与批不变性
- 训练位级确定、batch-invariant（KL0），支持 MXFP8/FP4 量化路径
- 基准脚本与 Perfetto trace，支持 Modal 多机分发测试

## 适用场景

- 在 B200/GB200 等 Blackwell GPU 上做多 LoRA 微调
- 作为 Spindle（Tinker 兼容 API）的后端运行训练
- 训练视觉语言模型（视觉编码器冻结）
- 复现基准测试并分析 MFU 与显存占用

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Loom is a lightweight, fast LLM training library for Spindle focused on multi-LoRA.
> L39: Loom is the native and best-supported backend for Spindle, an open-source Tinker-compatible API that you can self h

## 星数曲线

```mermaid
xychart-beta
    title "modal-labs/loom 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 17
    line [4, 6, 8, 10, 12, 15, 16, 16]
```

2026-12-20 4 → 2027-01-02 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ae77ed357f91` · [字段定义](../../DATASET.md)*
