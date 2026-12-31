# datamllab/LoopTitan

⭐ 522 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/datamllab/LoopTitan) · [官网](https://datamllab.github.io/LoopTitan/) · 组织维护

**给 MoE 研究者提供的 looped MoE 开放研究基础设施**

面向 looped mixture-of-experts 语言模型研究的 PyTorch 基础设施：将 9 类循环机制作为单一 ModelConfig 的字段，38 个配置通过 lineage 记录父子关系；训练前可在 CPU 上计算参数量、FLOPs 与 KV cache 三项预算以做等预算对照；提供与 Transformers Qwen3-MoE 的 logits/梯度/优化器步/缓存一致性校验，以及基于 TorchTitan 的训练与 Hugging Face 独立模型导出。每项研究与运行以公开 GitHub issue 记录，含失败路径，由 agent 按仓库自带规则执行；研究是否依赖循环本身受限于其报告的单种子设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 类循环机制为单一 PyTorch 模型的可配置字段，38 个配置带 lineage 溯源
- CPU 上一条命令计算参数量/FLOPs/KV cache 三预算，等预算对照不占 GPU
- 30 项数值与 Transformers Qwen3-MoE 容差校验，checkpoint 双向转换
- 研究全程以公开 GitHub issue 记录，agent 按仓库规则执行四技能（plan/implement/review/run）

## 适用场景

- 在同一代码库内实现并对比已发表的 looped MoE 设计
- 训练前评估不同配置的参数量、FLOPs 与 KV cache 是否等预算
- 复现或扩展 Phase 1 的 one-change 链实验
- 让 agent 按 bench 工作流提交并核验新的实验结果

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L14: Open PyTorch infrastructure for looped mixture-of-experts (MoE) language models.
> L21: - **Every path on the record.** Each study and each run is a public issue, failures included, written by agents (op
> L115: Training runs on TorchTitan with AdamW or Muon. Initial weights, data order and validation samples do not depend o

## 星数曲线

```mermaid
xychart-beta
    title "datamllab/LoopTitan 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 122 --> 558
    line [158, 198, 236, 259, 285, 295, 309, 327, 331, 334, 344, 350, 365, 372, 385, 393, 408, 423, 433, 439, 452, 456, 469, 479, 491, 509, 522]
```

2026-12-02 158 → 2026-12-31 522（+364）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2995253eed3d` · [字段定义](../../DATASET.md)*
